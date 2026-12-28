---
near_miss: "NM-5037"
symbol: "Freenet"
contract: "0x679F9eDfeA6A46097b082807cbA3d76fd2864BC2"
detected_at: "2026-12-26T06:30:33-05:00"
failed_check: "F4"
failed_detail: "buys/sells 97/75=1.29 (need >=2)"
margin_diff: -0.707
margin_diff_pct: -35.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 14.203
max_drawdown_pct: 0.0
chg_30m_pct: 14.203
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 11.942
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-5037 Freenet

Coin: [[Freenet-679f4bc2]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 97/75=1.29 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +222% (need +50..+300), 1h +222% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.13 (need >=0.82)
- [[Rule F3]] PASS: liq $42,403 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 97/75=1.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.72 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 14.203%, max drawdown 0.0%, 30m change 14.203%, first touch neither, hypothetical exit TIME_30M 11.942% → WIN
