# Ideas: where Prefixwise could go next (parked 2026-12-17)

Parked for later discussion, not a plan. Checked against main at 0.18.0, which already covers:
the hosted APIs, self-hosted vLLM, SGLang and LMCache (docs/ENGINES.md), several KV caches and
routing misses, `check`, `serve --optimize`, the ledger with owner labels, Prometheus and OTel.
Each idea should go to the maintainer as an issue or a spec here before any code.

## Inference serving

1. **Replay the ledger through a cache model.** Answer "how much HBM, or CPU/SSD offload
   through LMCache, gets the hit rate to X%?", "would the 1-hour TTL pay on these prompts?",
   "how much would routing by prefix beat round-robin?". Builds on `lifetime.py` and the fleet's
   routing-miss logic. Moves Prefixwise from explaining past misses to predicting future ones.
2. **Score KV-aware routers** (llm-d, NVIDIA Dynamo, vLLM production-stack, SGLang router):
   the share of reusable prefill each router lost against the best choice, and which request
   field to route sessions on. Extends the vLLM/SGLang data-parallel work.
3. **Disaggregated prefill/decode.** New causes: the KV transfer failed, the decode worker dropped
   it, the prefill pool was cold. Read the transfer events (for example NIXL in vLLM) as
   `engines.py` reads KV events today.
4. **Hints back to the engine.** `lifetime.py` estimates when a session's next turn comes; send
   that to the engine or router ("back in ~40 s: keep or offload, don't evict"). Overlaps the
   prewarm question left to the maintainer: ask first.

## Model and tokenizer

5. **Misses inside the chat template.** Same JSON prefix, different tokens: template changes
   between model versions, BOS, whitespace, how tool results are rendered. For self-hosted
   models, render with the model's Hugging Face template and compare tokens.
6. **Models without ordinary attention.** Hybrid (Mamba-style, sliding window) models reuse state
   only at checkpoint boundaries, so part of a prefix is never cacheable; MLA changes what a
   cached prefix costs in memory. A "not cacheable at this boundary" cause. SGLang's
   `full_attention` flag is the first step.
7. **Images and other non-text input.** Engines hash image inputs, so re-encoding or resizing
   breaks the prefix. A cause for "the image changed but looks the same", next to the existing
   masking of image data.

## Training and post-training

8. **RL rollouts** (verl, OpenRLHF, slime and similar, generating on vLLM or SGLang). GRPO samples
   many completions per prompt, agent rollouts run many turns, and every weight update flushes
   the KV cache. Add a "weight update" cause, a measure of how many completions in each group
   shared the prefix, and the same harness checks used for coding agents (timestamps, tool
   order). The largest new audience; reuses the engine work. **Suggested first.**
9. **Misses as training and eval data.** A public benchmark ranking agent harnesses (Claude Code,
   Codex, OpenHands, ...) by cache-friendliness, and a reward or lint signal for training agents
   to keep prompts cache-friendly. #359's eviction-reasons spec points this way.

## Security

10. **Tenant isolation.** A shared prefix saves money but is a timing side channel across tenants
    (vLLM `cache_salt`, providers' isolation rules). Report both: savings missed inside a tenant,
    and sharing that should not happen across tenants.

## Suggested order

1. #8 (RL rollouts): biggest new audience, reuses the engine work.
2. #1 (replay): clearest step up in value from existing parts; lays groundwork for #2 and #4.
3. #5 (template misses): small, closes a real blind spot for self-hosted users.
