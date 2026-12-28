---
near_miss: "NM-5188"
symbol: "Morty"
contract: "0xB0469a0181558D297cF2281fADb11B2dC2e1edC9"
detected_at: "2026-12-26T15:03:16-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.65 (need >=0.82)"
margin_diff: -0.169
margin_diff_pct: -20.61
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 11.525
max_drawdown_pct: -8.588
chg_30m_pct: 11.525
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 9.317
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5188 Morty

Coin: [[Morty-b046edc9]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.65 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +198% (need +50..+300), 1h +198% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.65 (need >=0.82)
- [[Rule F3]] PASS: liq $41,014 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 75/34=2.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.06 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 11.525%, max drawdown -8.588%, 30m change 11.525%, first touch neither, hypothetical exit TIME_30M 9.317% → WIN
