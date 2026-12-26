---
near_miss: "NM-5019"
symbol: "Freenet"
contract: "0xd6AF16970b6D78C201d6A3a3c4f9231612Dd4043"
detected_at: "2026-12-26T05:28:35-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.37 (need >=0.82)"
margin_diff: -0.455
margin_diff_pct: -55.49
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 7.574
max_drawdown_pct: 0.0
chg_30m_pct: 7.574
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 5.444
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5019 Freenet

Coin: [[Freenet-d6af4043]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.37 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +100% (need +50..+300), 1h +100% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.37 (need >=0.82)
- [[Rule F3]] PASS: liq $33,244 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 27/13=2.08 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.52 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 7.574%, max drawdown 0.0%, 30m change 7.574%, first touch neither, hypothetical exit F6_TIME 5.444% → WIN
