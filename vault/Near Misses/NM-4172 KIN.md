---
near_miss: "NM-4172"
symbol: "KIN"
contract: "0x66fdEd8De25a6B1B086a90cF11B7838271a8d301"
detected_at: "2026-12-24T03:52:48-05:00"
failed_check: "F4"
failed_detail: "buys/sells 82/73=1.12 (need >=2)"
margin_diff: -0.877
margin_diff_pct: -43.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 3.761
max_drawdown_pct: 0.0
chg_30m_pct: 3.761
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 1.706
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4172 KIN

Coin: [[KIN-66fdd301]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 82/73=1.12 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +230% (need +50..+300), 1h +230% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.03 (need >=0.82)
- [[Rule F3]] PASS: liq $42,818 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 82/73=1.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.28 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 3.761%, max drawdown 0.0%, 30m change 3.761%, first touch neither, hypothetical exit F6_TIME 1.706% → WIN
