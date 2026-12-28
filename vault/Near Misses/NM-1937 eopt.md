---
near_miss: "NM-1937"
symbol: "e/opt"
contract: "0xf6e39155E513822A5D97Dc1ae31EFd95D0523360"
detected_at: "2026-12-18T18:34:02-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/72=1.10 (need >=2)"
margin_diff: -0.903
margin_diff_pct: -45.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 56.117
max_drawdown_pct: 0.0
chg_30m_pct: 56.117
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 53.025
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1937 eopt

Coin: [[eopt-f6e33360]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/72=1.10 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +189% (need +50..+300), 1h +189% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.96 (need >=0.82)
- [[Rule F3]] PASS: liq $38,720 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/72=1.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.16 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 56.117%, max drawdown 0.0%, 30m change 56.117%, first touch TP, hypothetical exit TP 53.025% → WIN
