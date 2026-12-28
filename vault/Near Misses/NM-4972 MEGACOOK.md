---
near_miss: "NM-4972"
symbol: "MEGACOOK"
contract: "0x248d46bE7786fb3583790e3c4968588d71fccd05"
detected_at: "2026-12-26T02:33:25-05:00"
failed_check: "F4"
failed_detail: "buys/sells 90/76=1.18 (need >=2)"
margin_diff: -0.816
margin_diff_pct: -40.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 12.726
max_drawdown_pct: -2.414
chg_30m_pct: 12.726
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 10.494
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4972 MEGACOOK

Coin: [[MEGACOOK-248dcd05]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 90/76=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +239% (need +50..+300), 1h +239% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.22 (need >=0.82)
- [[Rule F3]] PASS: liq $43,214 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 90/76=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.58 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 12.726%, max drawdown -2.414%, 30m change 12.726%, first touch neither, hypothetical exit TIME_30M 10.494% → WIN
