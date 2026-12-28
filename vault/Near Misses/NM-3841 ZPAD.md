---
near_miss: "NM-3841"
symbol: "ZPAD"
contract: "0x9632F0e8e1520aF03a10eE3d82efD7A678023bFC"
detected_at: "2026-12-23T07:59:57-05:00"
failed_check: "F4"
failed_detail: "buys/sells 75/61=1.23 (need >=2)"
margin_diff: -0.77
margin_diff_pct: -38.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 14.948
max_drawdown_pct: 0.0
chg_30m_pct: 8.384
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 6.238
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3841 ZPAD

Coin: [[ZPAD-96323bfc]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 75/61=1.23 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +217% (need +50..+300), 1h +217% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] PASS: liq $40,751 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 75/61=1.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.43 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 14.948%, max drawdown 0.0%, 30m change 8.384%, first touch neither, hypothetical exit TIME_30M 6.238% → WIN
