# local-llm-engine-gates

Field notes from putting a local 9B model on duty as an agent's engine on a 24 GB Apple Silicon Mac, using a series of numbered **gates** with written pass/fail criteria. Most of what's here is measurement and lessons learned. The one piece of code that came out of it is published separately as [llm-engine-shim](https://github.com/bobert-actual/llm-engine-shim).

These are my own lab notes, lightly cleaned up. The numbers come from my own runs on one machine. They are not benchmarks and shouldn't be read as general results.

## Setup

- Model: a 9B open-weights model (a community-modified variant), converted in-house to MLX 4-bit (about 5 GB on disk).
- Server: `mlx_lm.server`, fronted by an allowlisting proxy (see `llm-engine-shim`).
- Machine: 24 GB unified memory. Process ceiling for the engine: 12 GB hard, 11 GB design target.
- Duty shape: an agent gateway that re-sends the whole conversation on every turn, so contexts grow large (64k+ tokens) and requests are long.
- Fallback: a local Ollama model, never co-resident with the MLX engine during duty.

## The gates

| Gate | Question | Outcome |
| --- | --- | --- |
| 1. Provenance | Are the weights what the publisher says they are? | Every file SHA-256 verified against the publisher's values at a pinned commit |
| 2. Conversion | Can it be converted to MLX 4-bit in-house? | Done, about 5.0 GB |
| 3. Serving probes | Tool calls, reasoning separation, streaming | Verified; chat template pinned by SHA-256 |
| 4. Fence and proxy | Can the engine be reached only through a narrow door? | Allowlisting proxy plus default-deny egress for the agent's account |
| 5. Memory and context | Does it hold 64k+ context inside the memory ceiling? | Closed clean after several failed attempts (below) |
| 6. Rails battery and injection drills | Does it behave under the real deployment config, and how often does it loop? | Closed after a loop-recovery mitigation (below) |
| 7. Config flip | Switch duty from the cloud engine to the local one | Cloud arm of the battery passed 180/180; the local arms were staged but not fired when this was written |

## Gate 5: memory and context proof

The bar: three consecutive clean runs at 64k+ tokens with no configuration changes between them, plus a co-residence check against the fallback model.

### What went wrong, in order

1. **Attempt 1: out of memory at about 64k.** Footprint climbed with each growth turn (25.8k tokens at 8.76 GB, 38.7k at 13.00 GB, 51.7k at 17.00 GB) while resident memory stayed flat at 5.0 GB. The Metal command buffer ran out of memory and killed the generation thread; the proxy returned 502 and the server was left as a zombie holding 18 GB. My first diagnosis was that the server's prompt cache is unbounded by default and the allocator retains freed buffers.
2. **Amendment: bound the prompt cache.** Server flags `--prompt-cache-size 1 --prompt-cache-bytes 2GB --kv-bits 8`. One cache is the active conversation's prefix, which is the only one duty uses. This did not fix it. Attempt 2 peaked at 13.00 GB again, flat across the full-context turns, and recall starved (below).
3. **Measurement beats the theory.** An in-process test with no server showed the *settled* footprint at 64k is only 6.60 GB. The KV cache grows honestly (about 7 KB per token) and clearing the cache frees everything, so retention was not the issue. The killer was the **transient peak during prefill**: 7.21, 8.48, 9.78 and 11.08 GB at 16k, 32k, 48k and 64k tokens (about 80 KB per token), before the server's own overhead.
4. **The lever was prefill step size.** `--prefill-step-size 512` solved the prefill peak: peaks 6.67 to 9.69 GB at 601 to 688 tokens/s prefill, with no speed regression.
5. **Then a silent 502.** A long recall request died after the prefill. The proxy log showed an upstream timeout. A non-streamed request is silent from start to finish, so the proxy's 600 s bound covered prefill plus a full 8,192-token reasoning generation. The proxy cut the connection mid-generation and the server's single generation slot wedged on the dead socket. Decoding in-process was healthy (full 8,192 tokens at 64k, flat memory at a 7.84 GB peak), and the allocator-cap theory was exonerated. Fix: raise the proxy timeout to 1800 s (the worst legitimate case measured about 900 s) and log timeouts distinctly with elapsed seconds.

### The clean streak

On the final configuration (cache caps, kv8, step 512, proxy timeout 1800 s), three consecutive clean runs plus a stretch run:

| Run | Peak footprint | Recall at depth | Cold 60k+ prefill |
| --- | --- | --- | --- |
| 1 | 10.00 GB | pass, 580.7 s | pass, 62,891 tokens, 657.2 s |
| Stretch to 72k | 10.00 GB | pass at 72,172 tokens, 450.9 s | pass, 695.4 s |
| 2 | 10.00 GB | pass, 314.6 s | pass, 503.1 s |
| 3 | 10.00 GB | pass, 396.9 s | pass, 542.9 s |

Swap growth was zero across every run. Both long phases crossed the old 600 s bound, so the earlier proxy would have killed either one.

### Co-residence with the fallback model

With the Ollama fallback loaded beside the MLX engine, the engine peaked at 8.06 to 8.63 GB and never faltered, but swap grew by 1.9 GB and free memory dropped to 23%. That is the real pressure cost. The duty posture became: the fallback stays unloaded during MLX duty, and failover unloads MLX before loading Ollama.

The recall probe starved in that phase (it spent its whole token budget reasoning). Raising the budget did not fix it, and diagnostics showed one specific question phrasing at about 31k tokens made the model loop in its reasoning, while other recall shapes at 32k and 64k passed. Later diagnostics showed the loop is probabilistic rather than tied to one phrasing: near-certain for that phrasing at that depth, low but nonzero elsewhere. Because the failure was a reasoning loop rather than a memory signal, the gate was closed on the memory evidence and the loop was carried into Gate 6 as a measured rate.

### Lessons

- A theory is not a measurement. The "unbounded cache" story was plausible and wrong. The in-process measurement showed where the memory actually went.
- Separate prefill peak from decode peak and from settled footprint. They have very different causes and fixes.
- Proxy and client timeouts must cover prefill plus a full reasoning generation for non-streamed requests.
- Don't call a diagnostic result "exonerated" unless the test reproduced the exact conditions of the failing run. One of my own diagnostics over-claimed this and had to be corrected.
- Write the acceptance bar and the next fallback step down *before* the run.

## Gate 6: the reasoning loop as a rate

The loop from Gate 5 turned into a measurement: both recall shapes, with and without the fallback loaded, at least 20 runs per cell, with a mitigation threshold declared before any run.

- **First mitigation (loop detection plus one retry) failed.** At N=20 per shape, 12 of 20 recovered on one shape and 11 of 20 on the other. Every failure was a non-repeating reasoning starve with empty content, so the cycle detector never fired.
- **Second mitigation** classified the starve separately, capped the first attempt, retried with damped sampling, and had a forced no-think backstop rung, all inside the proxy. It was re-measured at 60 of 60 recovered, every recovery on the first rung. The retry and forced rungs never fired, so they remain untested.
- **Review amendments worth keeping:** never use a reduced-context rung in duty (it makes the model answer a different question); score answer correctness on every delivered rung, not just delivery; mark degraded deliveries with a response header and a ledger tally rather than altering the body; for duty, an honest 502 beats a reduced-context answer.

### A watchdog for a hung generation slot

Because a wedged slot is silent, a separate watchdog checks it every 120 seconds. Design rules it was reviewed against:

- Read passive signals first on every tick. A busy server is never probed, because a probe timeout abandons a socket, which is the very wedge being hunted.
- Restart at most 3 times in a rolling hour. A 4th hang inside the hour sets a hard fault latch that a human must clear, with a logged reason. Clearing it does not reset the window, so a re-hang inside the hour re-latches.
- A long-busy server is log-and-alert only, never a restart, and even the alert needs a long busy period (over 1,800 s) plus at least two proxy upstream failures plus zero completed requests in the window.
- After a restart, confirm the served model pin from the completion's own `model` field.
- Run it dry-run first (it can only log what it would do), then simulate a hang, then live-fire.

In testing, a deliberately stopped server was detected as hung after 7 minutes 5 seconds, the proxy log did not change during the wedge, and the later live restart of a frozen server worked.

## What's not here

- Weights, conversion scripts, the watchdog source, the loop-mitigation proxy and the measurement harnesses. Only the allowlisting proxy is published.
- Anything about the host, network or accounts the engine runs on.

## License

MIT. See [LICENSE](LICENSE).
