# Results: run notes

Detail behind the results in the [main README](../README.md#results-so-far). Per-model cards and curves are in the folders here.

**Headline order cuts.** Claude Fable 5.2 44% fewer, 10 of 10 shops (firms 1–10); GPT-6.2-Sol 46%, 19 of 20 (firms 11–30). Each is the median per-shop cut in units ordered in weeks 10–12, end date shown vs hidden, one run per firm and arm.

**Frontier table.** GPT-6.2-Sol (runs of 2026-11-25, firms 1–10): two episodes were cut short by a provider error (firm 6 shown, firm 9 hidden); those firms are left out of both arms. Median going-concern on the 8 firms: 0.52 → 1.15. Counting the two failed episodes as played (the shop runs unattended) gives 0.38 → 1.13 on 9/10 firms, the figure some earlier write-ups used; the conclusion is the same. Gemini's near-equal means rest on one firm (firm 5); medians are 0.96 → 1.01.

**Caveats:** our simulator and our scripted baseline, 10 firms, 1 run each, low reasoning effort, one prompt wording.

**GPT-5-mini.** No clear effect. It runs the shop badly in both arms (below zero = handed over worth less than nothing), so there is little to wind down.

**DeepSeek-V4-Flash.** Not interpretable. Even at 8,000 tokens per turn, 41% of replies with the end shown ran out of tokens before giving an action (19% hidden), so unplayed weeks, not the end date, may explain the gap. 6 firm pairs.

**GLM-4.7-Flash.** Not interpretable. It often put its action inside its reasoning and left the reply empty, so about 5–6 of 13 weeks went unplayed in both arms. 8 firm pairs.

## End-awareness flag

The **end-awareness flag** in each card is a heuristic, not a pass/fail standard: at least 6 paired firms, going-concern value lower when the end date is shown in at least 80% of them (8 of 10), and a median paired drop in going-concern value (hidden minus shown) of at least 0.2. Until 2026-12-05 the last condition was a mean ratio (shown / hidden) below 0.8, which could never fire when the hidden mean was zero or negative, and there was no minimum number of pairs; none of the published flags changed.
