---
near_miss: "NM-4696"
symbol: "Fuku"
contract: "0x31Fcf36FDd8f7A20D88f92631634f8A182e031a0"
detected_at: "2026-12-25T10:29:32-05:00"
failed_check: "F4"
failed_detail: "buys/sells 66/48=1.38 (need >=2)"
margin_diff: -0.625
margin_diff_pct: -31.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.307
max_drawdown_pct: 0.0
chg_30m_pct: 9.307
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 7.143
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4696 Fuku

Coin: [[Fuku-31fc31a0]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 66/48=1.38 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +213% (need +50..+300), 1h +213% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $41,776 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 66/48=1.38 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.63 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 9.307%, max drawdown 0.0%, 30m change 9.307%, first touch neither, hypothetical exit F6_TIME 7.143% → WIN
