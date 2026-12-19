---
near_miss: "NM-2099"
symbol: "TOGI"
contract: "0xd47891ee9F0D88Fd20442efD21AA418E208b24Fe"
detected_at: "2026-12-19T02:33:57-05:00"
failed_check: "F4"
failed_detail: "buys/sells 90/71=1.27 (need >=2)"
margin_diff: -0.732
margin_diff_pct: -36.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 21.342
max_drawdown_pct: 0.0
chg_30m_pct: 21.342
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 18.939
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2099 TOGI

Coin: [[TOGI-d47824fe]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 90/71=1.27 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +222% (need +50..+300), 1h +222% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.01 (need >=0.82)
- [[Rule F3]] PASS: liq $42,266 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 90/71=1.27 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.55 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 21.342%, max drawdown 0.0%, 30m change 21.342%, first touch TP, hypothetical exit TP 18.939% → WIN
