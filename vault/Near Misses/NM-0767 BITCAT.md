---
near_miss: "NM-0767"
symbol: "BITCAT"
contract: "0x31EC65966b673267e18B2Feb4B380587BA5f684c"
detected_at: "2026-12-15T08:57:22-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/65=1.22 (need >=2)"
margin_diff: -0.785
margin_diff_pct: -39.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 14.983
max_drawdown_pct: 0.0
chg_30m_pct: 14.983
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 12.706
hypothetical_outcome: "WIN"
smart_wallet_count: 13
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0767 BITCAT

Coin: [[BITCAT-31ec684c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/65=1.22 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +177% (need +50..+300), 1h +177% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $34,992 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/65=1.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.31 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 14.983%, max drawdown 0.0%, 30m change 14.983%, first touch neither, hypothetical exit TIME_30M 12.706% → WIN
