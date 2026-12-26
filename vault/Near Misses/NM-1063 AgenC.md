---
near_miss: "NM-1063"
symbol: "AgenC"
contract: "0x8eE2c794f4d8f9D9eB6cfD9a04Eb5f7ab99D0B07"
detected_at: "2026-12-16T08:58:18-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.47 (need >=0.82)"
margin_diff: -0.349
margin_diff_pct: -42.56
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 454.519
max_drawdown_pct: -16.822
chg_30m_pct: 386.011
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.325
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-1063 AgenC

Coin: [[AgenC-8ee20b07]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.47 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +77.43% (need +50..+300), 1h +103% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.47 (need >=0.82)
- [[Rule F3]] PASS: liq $25,393 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 66/29=2.28 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.02 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 454.519%, max drawdown -16.822%, 30m change 386.011%, first touch TP, hypothetical exit TP 19.325% → WIN
