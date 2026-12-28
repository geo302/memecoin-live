---
near_miss: "NM-4617"
symbol: "JELLYT"
contract: "0x2EAB28e72efA1B8B57783F6b1c2B2fdCdc599B07"
detected_at: "2026-12-25T05:36:50-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.47 (need >=0.82)"
margin_diff: -0.354
margin_diff_pct: -43.17
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 170.515
max_drawdown_pct: 0.0
chg_30m_pct: 81.369
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.14
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-4617 JELLYT

Coin: [[JELLYT-2eab9b07]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.47 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +136% (need +50..+300), 1h +158% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.47 (need >=0.82)
- [[Rule F3]] PASS: liq $35,940 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 71/29=2.45 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.36 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 170.515%, max drawdown 0.0%, 30m change 81.369%, first touch TP, hypothetical exit TP 20.14% → WIN
