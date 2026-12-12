---
near_miss: "NM-0470"
symbol: "CHKS"
contract: "0xB989fE90AB51d2F2bD97f1ebeACcA7Ee61F391fe"
detected_at: "2026-12-12T11:24:55-05:00"
failed_check: "F1"
failed_detail: "5m +471% (need +50..+300), 1h +471% (need <= +3500)"
margin_diff: 171.0
margin_diff_pct: 57.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 3.788
max_drawdown_pct: 0.0
chg_30m_pct: 3.788
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 1.733
hypothetical_outcome: "WIN"
smart_wallet_count: 25
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0470 CHKS

Coin: [[CHKS-b98991fe]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +471% (need +50..+300), 1h +471% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +471% (need +50..+300), 1h +471% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.96 (need >=0.82)
- [[Rule F3]] PASS: liq $22,860 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 64/32=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.96 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 3.788%, max drawdown 0.0%, 30m change 3.788%, first touch neither, hypothetical exit F6_TIME 1.733% → WIN
