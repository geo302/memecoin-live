---
near_miss: "NM-2425"
symbol: "OSTR"
contract: "0x5971933cFe36B3358ae2A9d49a0c20aD0b77140E"
detected_at: "2026-12-19T18:26:38-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/67=1.18 (need >=2)"
margin_diff: -0.821
margin_diff_pct: -41.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 32.79
max_drawdown_pct: 0.0
chg_30m_pct: 24.316
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 30.161
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2425 OSTR

Coin: [[OSTR-5971140e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/67=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +162% (need +50..+300), 1h +162% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] PASS: liq $37,939 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/67=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.33 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 32.79%, max drawdown 0.0%, 30m change 24.316%, first touch TP, hypothetical exit TP 30.161% → WIN
