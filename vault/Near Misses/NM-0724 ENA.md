---
near_miss: "NM-0724"
symbol: "ENA"
contract: "0xbbF622dbf60E5DF1f94Dfd10C57E7708cE263b07"
detected_at: "2026-12-14T22:58:25-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.37 (need >=0.82)"
margin_diff: -0.445
margin_diff_pct: -54.27
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 156.11
max_drawdown_pct: -5.829
chg_30m_pct: 154.676
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.372
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0724 ENA

Coin: [[ENA-bbf63b07]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.37 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +132% (need +50..+300), 1h +132% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.37 (need >=0.82)
- [[Rule F3]] PASS: liq $28,286 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 44/17=2.59 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.55 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 156.11%, max drawdown -5.829%, 30m change 154.676%, first touch TP, hypothetical exit TP 22.372% → WIN
