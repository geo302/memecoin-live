---
near_miss: "NM-0219"
symbol: "COOL"
contract: "0x2a4F13c4c78AD182B7E02ec73620CeFcb160E777"
detected_at: "2026-12-07T18:53:16-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.61 (need >=0.82)"
margin_diff: -0.206
margin_diff_pct: -25.12
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.687
max_drawdown_pct: 0.0
chg_30m_pct: 9.687
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 7.515
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0219 COOL

Coin: [[COOL-2a4fe777]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.61 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +184% (need +50..+300), 1h +219% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.61 (need >=0.82)
- [[Rule F3]] PASS: liq $20,702 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 89/41=2.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.96 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 9.687%, max drawdown 0.0%, 30m change 9.687%, first touch neither, hypothetical exit F6_TIME 7.515% → WIN
