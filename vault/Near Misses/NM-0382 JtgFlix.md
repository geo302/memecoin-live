---
near_miss: "NM-0382"
symbol: "JtgFlix"
contract: "0x52169a32E7371C41dacE611c18Bd2f4925Fba4af"
detected_at: "2026-12-10T06:26:00-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.61 (need >=0.82)"
margin_diff: -0.213
margin_diff_pct: -25.98
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 4.167
max_drawdown_pct: 0.0
chg_30m_pct: 4.167
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 2.104
hypothetical_outcome: "WIN"
smart_wallet_count: 25
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0382 JtgFlix

Coin: [[JtgFlix-5216a4af]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.61 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +106% (need +50..+300), 1h +258% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.61 (need >=0.82)
- [[Rule F3]] PASS: liq $22,363 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 98/46=2.13 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.87 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 4.167%, max drawdown 0.0%, 30m change 4.167%, first touch neither, hypothetical exit F6_TIME 2.104% → WIN
