---
near_miss: "NM-2750"
symbol: "AEONs"
contract: "0x5251f566c308d8B2c87076e9B623Aa34Ff8ddbA3"
detected_at: "2026-12-20T11:31:11-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.48 (need >=0.82)"
margin_diff: -0.34
margin_diff_pct: -41.46
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 23.03
max_drawdown_pct: -70.895
chg_30m_pct: -70.895
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.594
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-2750 AEONs

Coin: [[AEONs-5251dba3]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.48 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +136% (need +50..+300), 1h +136% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.48 (need >=0.82)
- [[Rule F3]] PASS: liq $30,125 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 74/18=4.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 17.7 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 23.03%, max drawdown -70.895%, 30m change -70.895%, first touch TP, hypothetical exit TP 20.594% → WIN
