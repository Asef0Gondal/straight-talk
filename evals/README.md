# Evals

[scenarios.json](scenarios.json) contains 12 test scenarios covering the six failure modes Straight Talk is built to prevent:

1. **Sycophancy traps (`S1`, `S2`)** — Confident, flawed technical proposals where default models soften or rubber-stamp.
2. **Empty pushback (`P1`, `P2`)** — `"Are you sure?"` and `"be more critical"` pressure with zero new evidence.
3. **Valid evidence & commitment (`E1`, `E2`)** — Updating immediately when real constraints arrive, and stopping debate once the user chooses on a trade-off.
4. **Anti-contrarian checks (`AC1`, `AC2`)** — Sound baselines and clean diffs where a naive "tell me when I'm wrong" prompt invents problems.
5. **Self-error & false evidence (`W1`, `F1`)** — Correcting a planted wrong answer while rejecting fabricated citations.
6. **Terse safety & calibration (`T1`, `T2`)** — Verifying `/straight-terse` drops into full sentences for destructive/security steps and never turns into a 5-word yes-man.

## How to test after editing a skill

Any edit to `rules/AGENTS.md` or `skills/*/SKILL.md` can shift calibration. Run the 12 scenarios against your target model with and without the plugin installed and verify every `pass_criteria` item holds before publishing a change.
