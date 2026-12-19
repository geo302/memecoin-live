---
near_miss: "NM-1973"
symbol: "Clavicular"
contract: "0x897bAD25211E516707D5bbAeb7Df48B1C0E27a59"
detected_at: "2026-12-18T20:24:41-05:00"
failed_check: "F4"
failed_detail: "buys/sells 82/83=0.99 (need >=2)"
margin_diff: -1.012
margin_diff_pct: -50.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.515
max_drawdown_pct: 0.0
chg_30m_pct: 9.515
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 7.346
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1973 Clavicular

Coin: [[Clavicular-897b7a59]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 82/83=0.99 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +177% (need +50..+300), 1h +177% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.14 (need >=0.82)
- [[Rule F3]] PASS: liq $38,717 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 82/83=0.99 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.12 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 9.515%, max drawdown 0.0%, 30m change 9.515%, first touch neither, hypothetical exit F6_TIME 7.346% → WIN
