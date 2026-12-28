---
near_miss: "NM-3010"
symbol: "Timothée"
contract: "0x9bd4182a028b7c32F492CF0069Aa7EF8e900F7BA"
detected_at: "2026-12-21T02:16:34-05:00"
failed_check: "F4"
failed_detail: "buys/sells 65/51=1.27 (need >=2)"
margin_diff: -0.725
margin_diff_pct: -36.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 25.798
max_drawdown_pct: 0.0
chg_30m_pct: 25.798
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.306
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3010 Timothe

Coin: [[Timothe-9bd4f7ba]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 65/51=1.27 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +153% (need +50..+300), 1h +153% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $36,291 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 65/51=1.27 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.39 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 25.798%, max drawdown 0.0%, 30m change 25.798%, first touch TP, hypothetical exit TP 23.306% → WIN
