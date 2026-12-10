# Prefixwise: design analysis

Upstream `main` at `7ba0380` (0.14.0 plus #303–#305), measured 2026-12-09 with Python's `ast` module.
Diagram: [prefixwise-design.png](prefixwise-design.png) (vector: [prefixwise-design.svg](prefixwise-design.svg)).
For large request volumes and many conversations, see [SCALING.md](SCALING.md).

| | |
|---|---|
| Source | 38 modules, 21,575 lines, standard library only |
| Tests | 102 files, 35,298 lines (1.6× the source) |
| Largest modules | `proxy` 3,315 · `cli` 1,442 · `classifier` 1,195 · `findings` 1,163 · `pricing` 1,104 · `litellm_callback` 1,075 · `engines` 1,038 |
| Most depended on | `classifier`, `fingerprint` (11 modules each) · `pricing` (9) · `proxy`, `ledger`, `details` (8) |

## The shape

Data flows left to right through five layers:

1. **Ways in.** The HTTP proxy (`serve`, `run`, `collect`), `prefixwise.wrap` (`sdk`, `bedrock`), the LiteLLM callback, the vLLM/SGLang middleware (`asgi`), log imports, and the CLI, demo and CI gate.
2. **Edge.** `PrefixwiseProxy.prepare()` reads the request (`fingerprint`, provider shapes in `gemini` and `converse`, Anthropic `threads`, `fixes`, the engine KV-event join in `engines`). Then it is forwarded. Then `finalize()` builds a turn record.
3. **Boundary.** `TurnRecord` (`records`): hashes, positions, counts and usage, never text, versioned. It goes to a collector in the same process, over HTTP (`transport`), or through a Redis Stream (`log`).
4. **Control plane.** `Collector` keeps the conversation lanes and compares each turn with the one before. `classifier` names the cause, `details` the sub-reason, `compaction` the cost of a rebuild, `lifetime` the learned cache lifetimes, and `pricing` the dollars.
5. **Storage and outputs.** `Ledger` (SQLite, a writer thread), `sinks` (JSONL, ClickHouse), `metrics`/`prom`/`otel`, and `findings`/`api`/`explain` for the report, the HTTP API and offline explanation.

## What holds up

- **One pipeline.** Five ways in reach the same `prepare()`/`finalize()`, so a verdict means the same wherever it was recorded. The every-way-in test (#275, PR #285) checks this column by column.
- **A clean boundary.** The turn record carries no prompt text and is versioned. New fields ride inside entries an older collector already reads (`unspaced:`, `segments:`, `waited:`), so edges can be upgraded before their collector.
- **No import cycles at module load.** The runtime has no dependencies beyond the standard library.
- **Tests are 1.6× the source,** and the headline claims link to recorded runs.
- **Fail-open on the request path.** Since 0.14.0, ledger writes happen off it, on a writer thread.

## Where the design strains

| Finding | Evidence |
|---|---|
| `proxy.py` does too much | 3,315 lines: the HTTP server and handler (`make_handler`, a 414-line closure), the edge pipeline, upstream calls and retries, streaming and the startup banner. `PrefixwiseProxy` alone has 51 methods over 1,649 lines. |
| The pipeline is only reachable through an HTTP proxy object | `sdk`, `asgi`, `gateway_import`, `demo` and `cli` each construct a whole `PrefixwiseProxy` to use `prepare()`/`finalize()` as a library. |
| Very long functions | `make_handler` 414, `Collector._ingest_locked` 412, `classify` 382, `findings.render` 259, `build_parser` 255, `_prepare` 239 lines. |
| Cycles hidden by imports inside functions | `classifier → details → gemini → pricing → records → classifier`; `api ↔ explain ↔ proxy`; `bedrock ↔ sdk`. None runs at module load, but the modules are not layered. |
| Settings are spread out | 43 `PREFIXWISE_*` variables read in 18 modules, 15 of them as module constants, fixed when the module is first imported. |
| Private helpers shared across modules | 8 imports of `_names` between modules (`proxy` uses `collector._Lane` and `classifier._role_unchanged`; `bedrock` uses `sdk._Proxy`; `litellm_callback` uses `proxy._claude_code_session`; ...). |
| Stream handling is duplicated | `StreamAccumulator` (241 lines) is the proxy's. The middleware and the SDK keep their own, so the cut-stream fixes went into the proxy only (#184). |
| A second judging path | `importers.py` (Claude Code and Codex logs, 739 lines) judges by its own rules (the logs have usage, not bodies) and writes `LedgerEntry` rows directly, bypassing the pipeline and the collector. It can't be covered by the every-way-in check. |

## Suggested order of work

1. **Pin behaviour first:** every way in gives the same rows (#275, PR #285), so the refactors below change nothing silently.
2. **Extract a `pipeline.py`** from `proxy.py`: `prepare`, `finalize`, `record_failure` and the edge state they share. Keep the names importable from `prefixwise.proxy` (#278).
3. **One `streams.py`** for the proxy, the middleware and the SDK (#184).
4. **Split `classify()` and `_ingest_locked()`** into named steps with their own tests.
5. **Move shared types** (`Facts`, `RequestSnapshot`, the block helpers) into a small core module that everything else imports. The hidden cycles then go away.
6. **One `Settings` object,** read once at startup and passed in, instead of module constants read at import time.
7. **Make the cross-module helpers public,** or move them to where they are used.

Steps 2–5 touch the code with the most traffic, so each is best proposed on its issue before any code, as #278 does.
