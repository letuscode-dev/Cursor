# Deriv Differs — Quick Cheat Sheet

## Contract

- Type: **Differs** (`DIGITDIFF`)
- Win if last digit **≠** prediction
- Fair hit chance on prediction ≈ 10% → win ≈ 90%
- Payout usually small (~+5% to +15% on stake)

## Pick a strategy

| Code | Name | When to use |
| --- | --- | --- |
| S1 | Cold Digit | Clearest lowest-frequency digit in 50–100 ticks |
| S2 | Hot Avoidance | One digit ≥14–15% recently |
| S3 | Streak Break | Same digit 3+ times in last 5 ticks |
| S4 | Dual-Window | Cold on 25 **and** bottom-2 on 100; absent in last 10 |
| S5 | Session Quota | Always on — bankroll / daily stops |
| S6 | Payout-Aware | Only if payout beats `1/(1−freq(D))` |

## Default playbook (demo → live)

1. Run **S5** limits every session.
2. Primary entries: **S4**, else **S1**.
3. Optional scalp: **S3** only with tiny stake.
4. Gate every entry with **S6**.

## Hard rules

- Stake ≤ **1–2%** bankroll
- Stop at **+5%** or **−5%** day
- **No martingale**
- Prefer **5–7 ticks** for S1/S4
- Journal every trade

## Break-even reminder

Nine Differs wins at +10% ≈ one full loss. Protect the streak with filters, not bigger stakes.
