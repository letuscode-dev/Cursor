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
| S7 | Absence Timer | Digit missing ≥18–22 ticks — one shot only |
| S8 | Extremes Only | Restrict to cold `0` or `9` |
| S9 | Neighbor Fade | Cluster trio ≥60% of last 15 → Differs on mode |
| S10 | Flat Stand-Aside | Uniform 8–12% panel / bad payout → no trade |
| S11 | Echo Digits | Differs on digit from N ticks ago if it reappeared |
| S12 | Soft Pyramid | Raise stake only after wins; cut after losses |
| S13 | Volatility Switch | Calm Vol → selective; fast Vol → short + tight caps |
| S14 | Two-Tick Arming | Wait for live confirm tick before entry |
| S15 | Rotation Bank | Ban last traded digit for next 3 trades |
| S16 | Fixed-Win Clip | Stop after ~3 net wins / +3% unit |

## Default playbooks

**Selective (recommended)**  
S5 + S10 + S4 (else S1/S8) + S14 + S6 + S15 + S16

**Reactive scalp**  
S5 + S3 or S7 + tiny stake + S12 off (fixed 0.5–1%) + hard S16

**Always on wrappers**  
S5, S6, S10, S13, S15

## Hard rules

- Stake ≤ **1–2%** bankroll
- Stop at **+5%** or **−5%** day (or S16 clip sooner)
- **No martingale**
- Prefer **5–7 ticks** for S1/S4/S8/S14
- Journal every trade

## Break-even reminder

Nine Differs wins at +10% ≈ one full loss. Protect the streak with filters, not bigger stakes.
