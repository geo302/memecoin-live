---
near_miss: "NM-3195"
symbol: "SOLC"
contract: "0x9778686C3C96862AF5B432c741eb820Fa5907937"
detected_at: "2026-12-21T15:25:35-05:00"
failed_check: "F4"
failed_detail: "buys/sells 69/65=1.06 (need >=2)"
margin_diff: -0.938
margin_diff_pct: -46.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 21.433
max_drawdown_pct: 0.0
chg_30m_pct: 21.433
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.028
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3195 SOLC

Coin: [[SOLC-97787937]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 69/65=1.06 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +184% (need +50..+300), 1h +184% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $37,433 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 69/65=1.06 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.01 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 21.433%, max drawdown 0.0%, 30m change 21.433%, first touch TP, hypothetical exit TP 19.028% → WIN
