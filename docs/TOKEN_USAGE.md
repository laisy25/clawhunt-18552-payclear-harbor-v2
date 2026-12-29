# Token, time and wait record

The production numbers come from the DSH runtime's per-response usage records.
`inputTokens` is uncached input, `outputTokens` is completion, `cacheReadTokens`
is cached context read and `totalTokens` is their sum. Because historical context
is cached on every step, `totalTokens` is cumulative processed context, not a
count of unique tokens. No value is estimated.

## V1 production (through 2026-12-29 15:56 +08:00)

- Responses: 245
- Last response: 2026-12-29T15:56:47.161000+08:00
- Input: 1,032,296
- Output: 253,422
- Cached read: 97,292,160
- Total processed: 98,577,878

| Time bucket | Input | Output | Cached read | Total processed |
|---|---:|---:|---:|---:|
| M0 source, license, scope | 213,238 | 50,513 | 3,784,704 | 4,048,455 |
| M1 contract, starter, reference | 66,843 | 54,957 | 7,155,200 | 7,277,000 |
| M2 environment and Harbor | 76,890 | 18,131 | 14,499,840 | 14,594,861 |
| M3 trial/mutation | 52,199 | 26,156 | 15,038,720 | 15,117,075 |
| M4 trial 2/final mutation | 83,114 | 57,324 | 30,355,456 | 30,495,894 |
| M5 finalization and packaging | 540,012 | 46,341 | 26,458,240 | 27,044,593 |

## V2 expansion continuation (after 15:56)

The parent delivery session continued on 2026-12-29 and added the v2 clearing
reconciliation, sealing, audit replay, failpoint and recovery scope, plus the
recovery from the trial-isolation backup loss. The DSH parent session records
turns 4–6 as the v2 work; the 13 responses in the remainder of turn 3 after the
v1 extraction are included in the continuation total.

| Portion | Responses | Input | Output | Cached read | Total processed |
|---|---:|---:|---:|---:|---:|
| Turn 3 remainder | 13 | 17,646 | 11,823 | 7,304,448 | 7,333,917 |
| Turns 4–6 | 206 | 1,778,374 | 240,397 | 140,507,496 | 142,525,267 |
| V2 continuation total | 219 | 1,796,020 | 252,220 | 147,811,944 | 149,859,184 |
| Production turns 3–6 total | 464 | 2,828,316 | 505,642 | 245,104,104 | 248,437,062 |

The parent session was still open when this record was extracted; the final
production total is therefore a lower bound for the delivery turn. The v2 trial
numbers are separate and are not included above.

## Model trial sessions

| Attempt | Responses | Start | End | Input | Output | Cached read | Total |
|---|---:|---|---|---:|---:|---:|---:|
| v1 attempt 1 (upstream failure) | 6 | 2026-12-29T15:03:44.741000+08:00 | 2026-12-29T15:08:13.093000+08:00 | 26,527 | 1,044 | 228,352 | 255,923 |
| v1 attempt 2 (17/18 hidden) | 20 | 2026-12-29T15:20:46.575000+08:00 | 2026-12-29T15:31:13.835000+08:00 | 18,858 | 74,555 | 1,739,008 | 1,832,421 |
| v1 attempt 3 (18/18 hidden) | 25 | 2026-12-29T15:38:19.586000+08:00 | 2026-12-29T15:53:35.809000+08:00 | 424,086 | 88,032 | 3,118,208 | 3,630,326 |
| v2 attempt 4 (invalid; reference copied) | — | 2026-12-29T17:12:00+08:00 | 2026-12-29T17:22:00+08:00 | — | — | — | — |
| v2 attempt 5 (32/32 hidden) | 40 | 2026-12-29T17:27:55.498000+08:00 | 2026-12-29T17:46:03.319000+08:00 | 61,523 | 132,383 | 5,276,672 | 5,470,578 |

Attempt 1 ended with `PI_AI_ERROR: Upstream stream interrupted`; it is an
infrastructure failure, not a completed difficulty result. V1 attempts 2 and 3
and v2 attempt 5 are independent implementations. V2 attempt 4 is excluded
because it copied reference files; its usage is not counted. V2 attempt 5 was run
with the reference and hidden tests removed from the workspace; its first run was
31/32 because one hidden assertion over-specified whether a pending marker remains
after `close_after_state`, and the assertion was removed before the final 32/32
run. See `docs/MODEL_TRIAL.md`.

## Wall-time checkpoints

- V2 oracle (`oracle-v2b`): 1 m 34 s end-to-end; verifier 176 tests in 47.77 s.
- V2 nop (`nop-v2b`): 1 m 16 s end-to-end; verifier 27 failed / 149 passed in 37.63 s.
- V2 reference hidden suite: 32 passed in 164.79 s.
- V2 trial 5: 18 m 08 s, 32/32 hidden and 146/146 visible.
- V2 trial 4: about 10 m, invalid and excluded.
- V2 mutation run: 18:35–19:17 (about 42 m); baseline 32 passed in 201.8 s; 15/15 killed. See `docs/MUTATION_REPORT.md` and `docs/mutation_results.json`.
- Offline environment build: about 4 s after the base image was cached.

The raw machine-readable record is `docs/token_usage.json`.
