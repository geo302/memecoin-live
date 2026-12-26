---
near_miss: "NM-0277"
symbol: "BASKET"
contract: "0xA7b29966eed4bb961faB9c8fC56E2a6fc6C6F777"
detected_at: "2026-12-08T10:14:03-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.68 (need >=0.82)"
margin_diff: -0.143
margin_diff_pct: -17.44
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.845
max_drawdown_pct: 0.0
chg_30m_pct: 9.845
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 7.67
hypothetical_outcome: "WIN"
smart_wallet_count: 51
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0277 BASKET

Coin: [[BASKET-a7b2f777]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.68 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +79.64% (need +50..+300), 1h +213% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.68 (need >=0.82)
- [[Rule F3]] PASS: liq $20,138 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 94/45=2.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.86 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 9.845%, max drawdown 0.0%, 30m change 9.845%, first touch neither, hypothetical exit F6_TIME 7.67% → WIN
