---
near_miss: "NM-3935"
symbol: "humanso"
contract: "0xd9d4048DEB014D4146ADd07A14186BEDF3389D76"
detected_at: "2026-12-23T13:54:56-05:00"
failed_check: "F4"
failed_detail: "buys/sells 83/64=1.30 (need >=2)"
margin_diff: -0.703
margin_diff_pct: -35.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 24.07
max_drawdown_pct: 0.0
chg_30m_pct: 15.698
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.613
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3935 humanso

Coin: [[humanso-d9d49d76]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 83/64=1.30 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +203% (need +50..+300), 1h +203% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.02 (need >=0.82)
- [[Rule F3]] PASS: liq $39,540 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 83/64=1.30 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.61 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 24.07%, max drawdown 0.0%, 30m change 15.698%, first touch TP, hypothetical exit TP 21.613% → WIN
