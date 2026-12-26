---
near_miss: "NM-4040"
symbol: "Epstein"
contract: "0x8CC270f20d824B389924C97a2558a8C6f562a053"
detected_at: "2026-12-23T20:55:08-05:00"
failed_check: "F4"
failed_detail: "buys/sells 71/52=1.37 (need >=2)"
margin_diff: -0.635
margin_diff_pct: -31.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 24.62
max_drawdown_pct: 0.0
chg_30m_pct: 24.62
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.152
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4040 Epstein

Coin: [[Epstein-8cc2a053]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 71/52=1.37 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +209% (need +50..+300), 1h +209% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] PASS: liq $40,426 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 71/52=1.37 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.7 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 24.62%, max drawdown 0.0%, 30m change 24.62%, first touch TP, hypothetical exit TP 22.152% → WIN
