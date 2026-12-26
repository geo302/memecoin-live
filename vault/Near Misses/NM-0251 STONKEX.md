---
near_miss: "NM-0251"
symbol: "STONKEX"
contract: "0x52C979b4C6Bd4098E3779F48aE6c55ba6f63b777"
detected_at: "2026-12-08T01:13:41-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.62 (need >=0.82)"
margin_diff: -0.196
margin_diff_pct: -23.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 11.216
max_drawdown_pct: 0.0
chg_30m_pct: 11.216
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 9.014
hypothetical_outcome: "WIN"
smart_wallet_count: 48
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0251 STONKEX

Coin: [[STONKEX-52c9b777]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.62 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +81.41% (need +50..+300), 1h +234% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.62 (need >=0.82)
- [[Rule F3]] PASS: liq $21,217 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 93/42=2.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.05 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 11.216%, max drawdown 0.0%, 30m change 11.216%, first touch neither, hypothetical exit TIME_30M 9.014% → WIN
