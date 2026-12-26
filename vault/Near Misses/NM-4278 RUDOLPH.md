---
near_miss: "NM-4278"
symbol: "RUDOLPH"
contract: "0x19D930c594eb07c00309E2978f5405CF2005eA0C"
detected_at: "2026-12-24T09:39:48-05:00"
failed_check: "F4"
failed_detail: "buys/sells 65/63=1.03 (need >=2)"
margin_diff: -0.968
margin_diff_pct: -48.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 28.129
max_drawdown_pct: 0.0
chg_30m_pct: 28.129
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 25.592
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4278 RUDOLPH

Coin: [[RUDOLPH-19d9ea0c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 65/63=1.03 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +142% (need +50..+300), 1h +142% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.00 (need >=0.82)
- [[Rule F3]] PASS: liq $36,579 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 65/63=1.03 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.07 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 28.129%, max drawdown 0.0%, 30m change 28.129%, first touch TP, hypothetical exit TP 25.592% → WIN
