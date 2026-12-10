# Prefixwise at scale: many requests, many conversations

Upstream `main` at `1efd2f9` (0.15.0), 2026-12-10. It builds on [DESIGN-ANALYSIS.md](DESIGN-ANALYSIS.md), the project's
own scale design ([docs/specs/hyperscale.md](../docs/specs/hyperscale.md)) and its benchmark
([benchmarks/runs/2026-11-14-vm.md](../benchmarks/runs/2026-11-14-vm.md)). Diagram:
[prefixwise-scaling.png](prefixwise-scaling.png) (vector: [prefixwise-scaling.svg](prefixwise-scaling.svg)).

Each item below is a proposal. When work starts on one, it gets its own issue and its own branch.

## What is already built

- **Edge and collector, one boundary.** An *edge* (the proxy, `prefixwise.wrap`, the LiteLLM callback, the vLLM middleware) hashes each request where it is and emits one small turn record: hashes and counts, never text. A *collector* owns all conversation state, compares each turn with the one before, names the cause and writes the ledger. In one process the record crosses no wire; in a fleet it goes over HTTP (`prefixwise collect`) or a Redis Stream.
- **Partitioned by session.** On the Redis Stream, a session's records always go to the same partition (`crc32(session) % PREFIXWISE_LOG_PARTITIONS`, 16 by default). Each collector owns a set of partitions, replays the last day on start, and takes over a dead collector's unfinished records.
- **Bounded memory.** Sessions per collector (`PREFIXWISE_MAX_SESSIONS`, 10,000), the collector's remembered turns (`PREFIXWISE_SNAPSHOT_BYTES`, 256 MB), Anthropic threads (256 threads, 256 MB), the edge's send queue (10,000 records), and the stream (1,000,000 records per partition).
- **Ledger writes off the request path.** One writer thread per ledger commits in batches (SQLite in WAL mode), with backpressure past 10,000 queued rows.

## What limits it today

| Measure | Value | Source |
|---|---|---|
| One edge process | **about 100 requests/s**, flat from 1 to 128 clients; latency grows with load (p50 6.6 ms → 977 ms, p99 → 4.1 s at 128) | benchmark, 2026-11-14, 4 CPUs |
| Edge cost per request | **5.4 ms** on the benchmark's agent sessions (81–167 KB) | `benchmarks/bench.py --only profile`, 2026-12-10 (branch `bench-scale-parts`) |
| Where that goes | **JSON encoding 30%, masking volatile values 29%**, SHA-256 5% | the same run |
| Repeated work | about 3.5 JSON encodings per block per request; the fingerprinting pass runs twice; every turn re-encodes the whole conversation | the same run |
| Masking, at scale | done once per distinct block, cached for 32,768 blocks (`MASK_CACHE_ENTRIES`): it costs what is new, a session's own system prompt and each new message. With more distinct blocks in play than that (1,000 conversations of 50 messages is about 50,000), the cache is outgrown and blocks are masked again | `fingerprint.py` |
| One collector | 5,800–11,600 records/s (about 30 edges) | hyperscale.md |
| Memory per conversation | about 17 KB at the 10,000-session cap | benchmark |
| Ledger growth | about 547 bytes per request (10 M requests a day ≈ 5.5 GB a day); `report` on 33,000 rows takes 0.88 s | benchmark |

One process uses about one core (Python's GIL), and an edge's work is CPU work. So an edge process tops out at about 1,000 ms ÷ 5–10 ms ≈ 100–200 requests a second, depending on the requests, and adding clients only makes them queue.

A first profile with hand-made requests (every message the same text) put JSON encoding at 41% and masking under 1%: the repeated text hit the masking cache every time. The benchmark's sessions, with their own text, are the better guide.

## Proposals: many requests

1. **Encode each block once per request, reuse unchanged blocks across turns, and keep masking cached at scale** (small–medium). Encode a block's canonical bytes once and share them between the fingerprint, the request facts (`details.body_facts`) and the conversation's identity. Keep the previous turn's block hashes per conversation, so a turn encodes and masks only its new messages, whatever the size of the shared masking cache. That targets the 30% spent encoding and the 29% masking; `--only profile` measures the gain.
2. **Keep the agent's latency safe under overload** (medium). Today an overloaded edge only gets slower. Past a bound on requests in flight, forward without analysing and count what was skipped. For very high volume, an option to analyse a fixed share of *conversations* (by session hash) keeps whole conversations, so turn comparisons stay valid.
3. **Reuse connections to the provider** (medium). Every upstream call goes through `urlopen`, so it opens a new TCP and TLS connection. A keep-alive pool per upstream host (`http.client`, standard library) saves a handshake per call and avoids running out of local ports at high rates. The benchmark used plain HTTP on localhost, so it never measured this.
4. **Bound the threads** (medium; an asynchronous stream relay later, large). The server holds one thread per connection, and a streamed answer holds it for minutes (`PREFIXWISE_CLIENT_TIMEOUT` 120 s, upstream 600 s). A bounded pool that answers `503` when full, then possibly an asynchronous relay for streams.
5. **Several worker processes per host** (medium–large): `serve --workers N`, to use more than one core. It must route by conversation (item 6), so it comes with it.

## Proposals: many conversations

6. **Conversation affinity across edges** (medium). Some state stays on the edge: requests in flight, the wait for a stream to be recorded, Anthropic threads (held for an hour). When one conversation's turns land on different edges, those checks lose their context; hyperscale.md says this is "stated, not solved". Route by a session header at the load balancer (many clients put the session in the body, which a balancer cannot read), or dispatch by session inside `--workers`. Count the turns that arrive at an edge that has not seen their conversation.
7. **Partitions that can grow** (small–medium). With `crc32(session) % 16`, at most 16 collectors can share the work, and changing the count moves almost every session, with every collector stopped. Many fixed virtual partitions (say 256), assigned to collectors in ranges, let collectors be added by handing over partitions, with no stop.
8. **Conversations a collector has to forget** (medium). Past the session cap or the snapshot budget, a forgotten conversation's next turn reads as a false `first_write` or `unknown`. Count those evictions, document the sizing (sessions × about 17 KB), and consider keeping idle conversations on disk rather than dropping them.
9. **Reports on large ledgers** (medium). Hourly rollups (by cause, model, session) kept by the ledger's writer, plus retention by time, so `report` and the API need not scan every row. ClickHouse (`--sink`) stays the store for a whole fleet.
10. **The collector's single lock: leave it for now.** It orders a conversation's turns, the collector is not the bottleneck (about 30 edges' worth), and with the GIL, finer locks gain little. Revisit with free-threaded Python.

## Measure first: extending the benchmark

`benchmarks/bench.py` runs the real `prefixwise serve` as its own process in front of a fake provider (`benchmarks/upstream.py`, another process), and is organised as independent parts (`--only overhead throughput memory soak faults`). Each scale question can be one more part, reusing its `Upstream`, `Proxy` and `Session` helpers, with results added to the run's `.md` and `.json`.

| New part | What it runs | What it reports | For |
|---|---|---|---|
| `profile` | The edge pipeline in process, on generated agent conversations of 10–70 turns, under `cProfile` | ms per request; the share of JSON encoding, SHA-256 and masking; encodings per block | 1 |
| `tls` | The fake provider over HTTPS (a test certificate in `benchmarks/`; the proxy trusts it through `SSL_CERT_FILE`), sequential and at concurrency 32 | added latency per request with a TLS handshake each time; the same with a keep-alive pool, once there is one | 3 |
| `streams` | 250 → 2,000 concurrent streams lasting 30–60 s (the fake provider's chunk delay), plus short requests alongside | threads, file descriptors and RSS over time; latency of the short requests; refused connections | 2, 4 |
| `overload` | More clients than one edge serves, with a slow upstream | p50 and p99 of agent latency with and without the overload bypass; requests skipped | 2 |
| `sessions` | More conversations than the cap (20,000 sessions at a cap of 10,000), then turns on the forgotten ones | memory; how many turns read as a false `first_write` or `unknown` | 8 |
| `fleet` | One `prefixwise collect` and two edges, sessions sent with affinity and then round-robin; with the Redis Stream when `redis` is installed | records per second at the collector; rows that differ from a single proxy given the same traffic (the every-way-in comparison, #285) | 6, 7 |
| `ledger` | A ledger of 1 M and 10 M generated rows | `report` and `/api/v1/summary` time, file size; with rollups, once there are some | 9 |

Two changes to how it runs:
- **Load from separate processes.** A threaded load generator is held to one core by its own GIL, so at high concurrency it becomes the bottleneck it means to measure. Run the clients in several processes (`multiprocessing`).
- **Each proposal's branch runs the part it targets** before and after the change, on the same machine, and commits the run record under `benchmarks/runs/`, as the project's rules ask: numbers from a recorded run, not from memory.

## Suggested order

1. The `profile`, `tls` and `fleet` parts, so the changes below have a baseline.
2. Proposal 1 (encode once) and proposal 7 (virtual partitions): small, contained, and measurable.
3. Proposals 2 and 3: the agent's latency under load, and the real cost of reaching a provider over TLS.
4. Proposals 5 and 6 together, then 8 and 9, then 4.
