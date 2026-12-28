---
near_miss: "NM-2563"
symbol: "POOP"
contract: "0x9E1013774728C4D8dB1ED05E05Bf279434c4a30d"
detected_at: "2026-12-20T01:50:25-05:00"
failed_check: "F4"
failed_detail: "buys/sells 74/64=1.16 (need >=2)"
margin_diff: -0.844
margin_diff_pct: -42.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 22.222
max_drawdown_pct: -5.3
chg_30m_pct: 22.222
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.802
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2563 POOP

Coin: [[POOP-9e10a30d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 74/64=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +169% (need +50..+300), 1h +169% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] PASS: liq $38,208 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 74/64=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.21 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 22.222%, max drawdown -5.3%, 30m change 22.222%, first touch TP, hypothetical exit TP 19.802% → WIN
