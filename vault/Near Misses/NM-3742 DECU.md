---
near_miss: "NM-3742"
symbol: "DECU"
contract: "0xE398ccd0118Be30376034Aed276065f2aFe62CD3"
detected_at: "2026-12-23T01:34:08-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/66=1.23 (need >=2)"
margin_diff: -0.773
margin_diff_pct: -38.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 22.605
max_drawdown_pct: 0.0
chg_30m_pct: 22.605
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.177
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3742 DECU

Coin: [[DECU-e3982cd3]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/66=1.23 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +250% (need +50..+300), 1h +250% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.01 (need >=0.82)
- [[Rule F3]] PASS: liq $42,786 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/66=1.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.46 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 22.605%, max drawdown 0.0%, 30m change 22.605%, first touch TP, hypothetical exit TP 20.177% → WIN
