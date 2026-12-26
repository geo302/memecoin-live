---
near_miss: "NM-3161"
symbol: "MTRA"
contract: "0x8D02E5126dE904732e9c8CAbbaCe9D25Eb6Ed5B6"
detected_at: "2026-12-21T13:12:29-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.31 (need >=0.82)"
margin_diff: -0.511
margin_diff_pct: -62.32
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 38.528
max_drawdown_pct: 0.0
chg_30m_pct: 38.528
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.921
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-3161 MTRA

Coin: [[MTRA-8d02d5b6]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.31 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +116% (need +50..+300), 1h +116% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.31 (need >=0.82)
- [[Rule F3]] PASS: liq $33,532 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 29/13=2.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.77 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 38.528%, max drawdown 0.0%, 30m change 38.528%, first touch TP, hypothetical exit TP 23.921% → WIN
