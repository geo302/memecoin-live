---
near_miss: "NM-0703"
symbol: "eSHRINCS"
contract: "0x10C6B4D34D57889E6eD59852D0b893C356E64Ba3"
detected_at: "2026-12-14T05:03:41-05:00"
failed_check: "F7"
failed_detail: "F7 FAIL top-10 holders (excl. LP/pool/burn) 100.0% > 40% [top10 100.0%, hp no; not reported: GoPlus taxes]"
margin_diff: null
margin_diff_pct: null
f7_status: "FAIL"
tracking_status: "done"
max_gain_pct: 323.364
max_drawdown_pct: -1.246
chg_30m_pct: 237.072
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.372
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F7", "win"]
---
# Near miss NM-0703 eSHRINCS

Coin: [[eSHRINCS-10c64ba3]]  ·  Failed only: [[Rule F7]]  ·  [[Near Misses]]

Never traded. Failed **F7**: F7 FAIL top-10 holders (excl. LP/pool/burn) 100.0% > 40% [top10 100.0%, hp no; not reported: GoPlus taxes]

## All checks
- [[Rule F1]] PASS: 5m +118% (need +50..+300), 1h +118% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $28,724 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 70/24=2.92 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.67 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] FAIL: F7 FAIL top-10 holders (excl. LP/pool/burn) 100.0% > 40% [top10 100.0%, hp no; not reported: GoPlus taxes]

## 30-minute tracking
status done, max gain 323.364%, max drawdown -1.246%, 30m change 237.072%, first touch TP, hypothetical exit TP 20.372% → WIN
