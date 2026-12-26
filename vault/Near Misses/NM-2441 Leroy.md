---
near_miss: "NM-2441"
symbol: "Leroy"
contract: "0xca1348F3F933612EAdf5CEA776767D721561eF4F"
detected_at: "2026-12-19T19:24:08-05:00"
failed_check: "F4"
failed_detail: "buys/sells 76/65=1.17 (need >=2)"
margin_diff: -0.831
margin_diff_pct: -41.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 56.879
max_drawdown_pct: 0.0
chg_30m_pct: 56.879
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.831
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2441 Leroy

Coin: [[Leroy-ca13ef4f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 76/65=1.17 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +149% (need +50..+300), 1h +149% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.99 (need >=0.82)
- [[Rule F3]] PASS: liq $37,039 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 76/65=1.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.33 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 56.879%, max drawdown 0.0%, 30m change 56.879%, first touch TP, hypothetical exit TP 20.831% → WIN
