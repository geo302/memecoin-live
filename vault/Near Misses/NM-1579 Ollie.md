---
near_miss: "NM-1579"
symbol: "Ollie"
contract: "0x4E2b89469dca9fA1dD39c301a6c691e08B21bFbD"
detected_at: "2026-12-17T19:59:59-05:00"
failed_check: "F4"
failed_detail: "buys/sells 80/71=1.13 (need >=2)"
margin_diff: -0.873
margin_diff_pct: -43.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 17.978
max_drawdown_pct: -4.164
chg_30m_pct: 17.978
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 15.641
hypothetical_outcome: "WIN"
smart_wallet_count: 38
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1579 Ollie

Coin: [[Ollie-4e2bbfbd]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 80/71=1.13 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +177% (need +50..+300), 1h +177% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $36,356 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 80/71=1.13 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.18 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 17.978%, max drawdown -4.164%, 30m change 17.978%, first touch neither, hypothetical exit TIME_30M 15.641% → WIN
