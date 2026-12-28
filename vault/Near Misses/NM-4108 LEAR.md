---
near_miss: "NM-4108"
symbol: "LEAR"
contract: "0x97892c6774C14B81C92a4302C2F2C15032D1dC8D"
detected_at: "2026-12-24T00:33:57-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/70=1.16 (need >=2)"
margin_diff: -0.843
margin_diff_pct: -42.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 3.598
max_drawdown_pct: 0.0
chg_30m_pct: 3.598
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 1.547
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4108 LEAR

Coin: [[LEAR-9789dc8d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/70=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +265% (need +50..+300), 1h +265% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] PASS: liq $44,263 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/70=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.3 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 3.598%, max drawdown 0.0%, 30m change 3.598%, first touch neither, hypothetical exit F6_TIME 1.547% → WIN
