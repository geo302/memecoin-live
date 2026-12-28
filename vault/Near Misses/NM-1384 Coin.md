---
near_miss: "NM-1384"
symbol: "Coin"
contract: "0xff25230faD9CFB12AfA9428c37eCB6d9fCA30b07"
detected_at: "2026-12-17T08:08:37-05:00"
failed_check: "F7"
failed_detail: "F7 FAIL top-10 holders (excl. LP/pool/burn) 100.0% > 40% [top10 100.0%, hp no; not reported: GoPlus taxes]"
margin_diff: null
margin_diff_pct: null
f7_status: "FAIL"
tracking_status: "done"
max_gain_pct: 54.126
max_drawdown_pct: -22.322
chg_30m_pct: 45.817
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -23.046
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F7", "loss"]
---
# Near miss NM-1384 Coin

Coin: [[Coin-ff250b07]]  ·  Failed only: [[Rule F7]]  ·  [[Near Misses]]

Never traded. Failed **F7**: F7 FAIL top-10 holders (excl. LP/pool/burn) 100.0% > 40% [top10 100.0%, hp no; not reported: GoPlus taxes]

## All checks
- [[Rule F1]] PASS: 5m +153% (need +50..+300), 1h +509% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.96 (need >=0.82)
- [[Rule F3]] PASS: liq $56,815 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 139/53=2.62 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.2 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] FAIL: F7 FAIL top-10 holders (excl. LP/pool/burn) 100.0% > 40% [top10 100.0%, hp no; not reported: GoPlus taxes]

## 30-minute tracking
status done, max gain 54.126%, max drawdown -22.322%, 30m change 45.817%, first touch SL, hypothetical exit STOP -23.046% → LOSS
