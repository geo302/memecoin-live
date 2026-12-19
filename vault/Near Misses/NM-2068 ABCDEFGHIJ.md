---
near_miss: "NM-2068"
symbol: "ABCDEFGHIJ"
contract: "0x68136822E332725C4fFC984F8F392fc5EF7a57a8"
detected_at: "2026-12-19T01:00:22-05:00"
failed_check: "F4"
failed_detail: "buys/sells 66/62=1.06 (need >=2)"
margin_diff: -0.935
margin_diff_pct: -46.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 24.215
max_drawdown_pct: 0.0
chg_30m_pct: 24.215
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.755
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2068 ABCDEFGHIJ

Coin: [[ABCDEFGHIJ-681357a8]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 66/62=1.06 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +122% (need +50..+300), 1h +122% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $35,082 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 66/62=1.06 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.08 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 24.215%, max drawdown 0.0%, 30m change 24.215%, first touch TP, hypothetical exit TP 21.755% → WIN
