---
near_miss: "NM-5073"
symbol: "SHEEP"
contract: "0x4E7218384Bd2Ed432Db0beA92E2E7666929B2FEB"
detected_at: "2026-12-26T08:39:38-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/59=1.37 (need >=2)"
margin_diff: -0.627
margin_diff_pct: -31.35
f7_status: "PASS"
tracking_status: "tracking"
max_gain_pct: 28.226
max_drawdown_pct: 0.0
chg_30m_pct: null
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 25.687
hypothetical_outcome: null
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "tracking"]
---
# Near miss NM-5073 SHEEP

Coin: [[SHEEP-4e722feb]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/59=1.37 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +207% (need +50..+300), 1h +207% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $41,562 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/59=1.37 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.68 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status tracking, max gain 28.226%, max drawdown 0.0%, 30m change None%, first touch TP, hypothetical exit TP 25.687% → tracking
