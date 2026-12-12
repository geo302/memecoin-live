---
near_miss: "NM-0268"
symbol: "欢迎"
contract: "0x9a40Ab4a488b982CcC00Ef73bc5816dF05806777"
detected_at: "2026-12-08T06:13:37-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.60 (need >=0.82)"
margin_diff: -0.216
margin_diff_pct: -26.34
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.842
max_drawdown_pct: 0.0
chg_30m_pct: 9.842
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 7.667
hypothetical_outcome: "WIN"
smart_wallet_count: 53
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0268 coin

Coin: [[coin-9a406777]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.60 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +93.45% (need +50..+300), 1h +240% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.60 (need >=0.82)
- [[Rule F3]] PASS: liq $21,484 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 91/42=2.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.94 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 9.842%, max drawdown 0.0%, 30m change 9.842%, first touch neither, hypothetical exit F6_TIME 7.667% → WIN
