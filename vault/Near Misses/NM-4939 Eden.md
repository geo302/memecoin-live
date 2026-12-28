---
near_miss: "NM-4939"
symbol: "Eden"
contract: "0x21FB5CB1942048D207e03B68d043329Ebf3aaba3"
detected_at: "2026-12-26T00:50:34-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.46 (need >=0.82)"
margin_diff: -0.357
margin_diff_pct: -43.54
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 153.283
max_drawdown_pct: 0.0
chg_30m_pct: 99.074
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 33.689
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-4939 Eden

Coin: [[Eden-21fbaba3]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.46 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +182% (need +50..+300), 1h +209% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.46 (need >=0.82)
- [[Rule F3]] PASS: liq $27,953 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 99/32=3.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.65 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 153.283%, max drawdown 0.0%, 30m change 99.074%, first touch TP, hypothetical exit TP 33.689% → WIN
