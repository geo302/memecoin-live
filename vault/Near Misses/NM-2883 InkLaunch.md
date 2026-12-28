---
near_miss: "NM-2883"
symbol: "InkLaunch"
contract: "0x4FA667C3e7F143fF009AC23d95c922720e79B939"
detected_at: "2026-12-20T17:45:52-05:00"
failed_check: "F4"
failed_detail: "buys/sells 65/55=1.18 (need >=2)"
margin_diff: -0.818
margin_diff_pct: -40.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 32.753
max_drawdown_pct: 0.0
chg_30m_pct: 32.753
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 28.348
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2883 InkLaunch

Coin: [[InkLaunch-4fa6b939]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 65/55=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +150% (need +50..+300), 1h +150% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.82 (need >=0.82)
- [[Rule F3]] PASS: liq $36,310 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 65/55=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.19 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 32.753%, max drawdown 0.0%, 30m change 32.753%, first touch TP, hypothetical exit TP 28.348% → WIN
