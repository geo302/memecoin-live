---
near_miss: "NM-0265"
symbol: "你好"
contract: "0x28D9e5c0624D97984e86B006fCAA3b4682c5F777"
detected_at: "2026-12-08T05:53:36-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.60 (need >=0.82)"
margin_diff: -0.22
margin_diff_pct: -26.83
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 5.927
max_drawdown_pct: 0.0
chg_30m_pct: 4.556
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 2.485
hypothetical_outcome: "WIN"
smart_wallet_count: 51
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0265 coin

Coin: [[coin-28d9f777]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.60 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +78.49% (need +50..+300), 1h +260% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.60 (need >=0.82)
- [[Rule F3]] PASS: liq $21,927 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 95/45=2.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.82 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 5.927%, max drawdown 0.0%, 30m change 4.556%, first touch neither, hypothetical exit F6_TIME 2.485% → WIN
