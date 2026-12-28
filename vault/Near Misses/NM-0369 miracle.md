---
near_miss: "NM-0369"
symbol: "miracle"
contract: "0x92e403983B1FE0743B928101026454d8019ea926"
detected_at: "2026-12-10T04:14:19-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.65 (need >=0.82)"
margin_diff: -0.169
margin_diff_pct: -20.61
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 5.002
max_drawdown_pct: 0.0
chg_30m_pct: 5.002
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 2.922
hypothetical_outcome: "WIN"
smart_wallet_count: 45
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0369 miracle

Coin: [[miracle-92e4a926]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.65 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +116% (need +50..+300), 1h +231% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.65 (need >=0.82)
- [[Rule F3]] PASS: liq $21,262 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 88/44=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.65 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 5.002%, max drawdown 0.0%, 30m change 5.002%, first touch neither, hypothetical exit F6_TIME 2.922% → WIN
