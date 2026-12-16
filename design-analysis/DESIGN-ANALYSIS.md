# Prefixwise: design analysis

Upstream `main` at `792f994` (0.17.0 plus the Unreleased changes of 2026-12-14), measured 2026-12-16 with Python's `ast` module.
First written on `7ba0380` (0.14.0, 2026-12-09); the figures then are given in brackets where they changed.
Diagram: [prefixwise-design.png](prefixwise-design.png) (vector: [prefixwise-design.svg](prefixwise-design.svg)).
For large request volumes and many conversations, see [SCALING.md](SCALING.md).

| | |
|---|---|
| Source | 42 modules, 25,046 lines [38, 21,575], standard library only |
| Rust | `rust/prefixwise-edge` (6,950 lines, 1,764 of tests) and `rust/prefixwise-copy` (574 lines, 397 of tests), new since 0.14.0 |
| Tests | 112 files, 40,226 lines [102, 35,298]: 1.6× the Python source |
| Largest modules | `proxy` 4,076 [3,315] · `cli` 1,587 · `classifier` 1,226 · `litellm_callback` 1,194 · `findings` 1,185 · `pricing` 1,142 · `collector` 1,111 · `engines` 1,038 |
| Most depended on | `pricing`, `fingerprint` (12 modules each) · `records`, `classifier` (11) · `proxy`, `details` (8) |

## The shape

Data flows left to right through five layers:

1. **Ways in.** The HTTP proxy (`serve`, `run`, `collect`), `prefixwise.wrap` (`sdk`, `bedrock`), the LiteLLM callback, the vLLM/SGLang middleware (`asgi`), log imports, the copy intake (`intake`, `intake_pool`: `POST /api/v1/copies` on `collect`), and the CLI, demo and CI gate. Outside Python, a Rust gateway either embeds the edge crate (`prefixwise-edge`) or sends copies with `prefixwise-copy`.
2. **Edge.** `PrefixwiseProxy.prepare()` reads the request (`fingerprint`, provider shapes in `gemini` and `converse`, Anthropic `threads`, `fixes`, the engine KV-event join in `engines`). Then it is forwarded. Then `finalize()` builds a turn record. The copy intake replays each copy through the same two calls on the call's own clock (`gateway_import.Replay`). The Rust edge is a second implementation of this layer.
3. **Boundary.** `TurnRecord` (`records`): hashes, positions, counts and usage, never text, versioned. It goes to a collector in the same process, over HTTP (`transport`), or through a Redis Stream (`log`). `serve` and `collect` hold callers to scoped keys (`auth`, `keyfile`: `proxy`, `ingest`, `read`, `admin`; TLS and mTLS; one org per key).
4. **Control plane.** `Collector` keeps the conversation lanes and compares each turn with the one before. `classifier` names the cause, `details` the sub-reason, `compaction` the cost of a rebuild, `lifetime` the learned cache lifetimes, and `pricing` the dollars. A turn an edge shed under load is written as a row with its spend and no verdict.
5. **Storage and outputs.** `Ledger` (SQLite, a writer thread, schema 15), `sinks` (JSONL, ClickHouse), `metrics`/`prom`/`otel`, and `findings`/`api`/`explain` for the report, the HTTP API and offline explanation.

## What holds up

- **One pipeline.** Six Python ways in (the proxy, the SDK wrap, the LiteLLM callback, the middleware, the gateway import and the copy intake) reach the same `prepare()`/`finalize()`, so a verdict means the same wherever it was recorded. The every-way-in test that would check this column by column is proposed in #275 (PR #285, open).
- **A second edge held to the same bytes.** The Rust edge replays 73 single-turn cases and 6 sequences (`tests/edge_fixtures`, written by `tools/edge_fixtures.py` from the Python edge). CI checks both sides, so an edge change in Python that changes a record fails until the Rust edge does the same.
- **A clean boundary.** The turn record carries no prompt text and is versioned. New fields ride inside entries an older collector already reads (`unspaced:`, `segments:`, `waited:`), so edges can be upgraded before their collector.
- **No import cycles at module load.** `auth` names `keyfile` only under `TYPE_CHECKING`. The runtime has no dependencies beyond the standard library.
- **Tests are 1.6× the source,** and the headline claims link to recorded runs.
- **Fail-open on the request path.** Ledger writes happen off it, on a writer thread (since 0.14.0). The copy intake answers 202 at once, and the Rust edge sheds its own work under load, so neither ever holds up a gateway.

## Where the design strains

| Finding | Evidence |
|---|---|
| `proxy.py` does too much, and more than in 0.14.0 | 4,076 lines [3,315]: the HTTP server and handler (`make_handler`, a 566-line closure [414]), connection limits, the edge pipeline, upstream calls and retries, streaming and the startup banner. `PrefixwiseProxy` alone has 53 methods over 1,721 lines [51, 1,649]. |
| The pipeline is only reachable through an HTTP proxy object | `sdk`, `asgi`, `gateway_import`, `demo` and `cli` each construct a whole `PrefixwiseProxy` to use `prepare()`/`finalize()` as a library. The copy intake reaches it the same way, through `gateway_import`. |
| Two edges to keep in step | Every change to what the edge records (blocks, facts, parameters) now lands twice: in Python and in `rust/prefixwise-edge`, plus a regenerated fixture. The fixtures catch a difference, but they cannot write the Rust half. |
| Very long functions | `make_handler` 566 [414], `Collector._ingest_locked` 433 [412], `classify` 382, `build_parser` 313 [255], `findings.render` 267 [259], `_prepare` 255 [239], `serve` 222 lines. |
| Cycles hidden by imports inside functions | `classifier → details → gemini → pricing → records → classifier`; a larger one through the HTTP side, 7 modules [3]: `api`, `explain`, `gateway_import`, `intake`, `intake_pool`, `keyfile`, `proxy`; and `bedrock ↔ sdk`. None runs at module load, but the modules are not layered. |
| Settings are spread out | 56 `PREFIXWISE_*` variables named in 22 modules [43 in 17], 27 of them read into module-level constants, fixed when the module is first imported [16]. |
| Private helpers shared across modules | 22 private names imported between 11 pairs of modules [19]: `proxy` uses `collector._Lane`, `_SessionMap`, `_best_parent`, `_identity` and `classifier._role_unchanged`; `transport` uses `collector._identity`; `bedrock` uses `sdk._Proxy`; `litellm_callback` uses `proxy._claude_code_session` and four `converse` helpers; `intake_pool` uses `gateway_import._get`. |
| Stream ends are handled in several places | The proxy, the middleware and the SDK share `StreamAccumulator` (241 lines) to read a stream, but each decides by itself when a stream has ended, was cut or was abandoned. The cut-stream fixes of #186 went into the proxy only (#184, still open). Bedrock's event stream has its own taps, and the Rust edge its own reader. |
| A second judging path | `importers.py` (Claude Code and Codex logs, 739 lines) judges by its own rules (the logs have usage, not bodies) and writes `LedgerEntry` rows directly, bypassing the pipeline and the collector. It can't be covered by the every-way-in check. |

## Suggested order of work

1. **Pin behaviour first:** every way in gives the same rows (#275, PR #285), so the refactors below change nothing silently. The edge fixtures already pin the edge's records; #285 pins the rows.
2. **Extract a `pipeline.py`** from `proxy.py`: `prepare`, `finalize`, `record_failure` and the edge state they share. Keep the names importable from `prefixwise.proxy` (#278). The SDK, the middleware, the gateway import and the copy intake would then use the pipeline without an HTTP proxy object.
3. **One `streams.py`** for the proxy, the middleware and the SDK (#184): reading a stream and deciding when it has ended.
4. **Split `classify()` and `_ingest_locked()`** into named steps with their own tests.
5. **Move shared types** (`Facts`, `RequestSnapshot`, the block helpers) into a small core module that everything else imports. The hidden cycles then go away.
6. **One `Settings` object,** read once at startup and passed in, instead of module constants read at import time.
7. **Make the cross-module helpers public,** or move them to where they are used.

Steps 2–5 touch the code with the most traffic, so each is best proposed on its issue before any code, as #278 does. Any of them that changes a record changes a fixture too, and so the Rust edge.

Measured from the source with Python's `ast` module: physical lines; imports between `prefixwise` modules, at module level and inside functions (a cycle counts imports in any function, none under `TYPE_CHECKING` at module level); a setting is a `PREFIXWISE_*` name in a module's text, and fixed at import when it is read outside any function or class. Rust lines are `src/*.rs` and `tests/*.rs`.
