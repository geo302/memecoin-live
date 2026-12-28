---
near_miss: "NM-2346"
symbol: "Chernobyl"
contract: "0xb2305d0C8D3A99Ac6457C707529d271F8007f291"
detected_at: "2026-12-19T14:24:01-05:00"
failed_check: "F4"
failed_detail: "buys/sells 75/70=1.07 (need >=2)"
margin_diff: -0.929
margin_diff_pct: -46.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 21.853
max_drawdown_pct: 0.0
chg_30m_pct: 21.853
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.44
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2346 Chernobyl

Coin: [[Chernobyl-b230f291]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 75/70=1.07 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +163% (need +50..+300), 1h +163% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] PASS: liq $37,815 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 75/70=1.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.12 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 21.853%, max drawdown 0.0%, 30m change 21.853%, first touch TP, hypothetical exit TP 19.44% → WIN
