---
near_miss: "NM-1137"
symbol: "BEANIE"
contract: "0xDcb4222504c396a77eEa2AD1bCE4cF21EB3C97Be"
detected_at: "2026-12-16T15:00:01-05:00"
failed_check: "F4"
failed_detail: "buys/sells 65/59=1.10 (need >=2)"
margin_diff: -0.898
margin_diff_pct: -44.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 49.786
max_drawdown_pct: 0.0
chg_30m_pct: 42.416
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 29.685
hypothetical_outcome: "WIN"
smart_wallet_count: 30
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1137 BEANIE

Coin: [[BEANIE-dcb497be]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 65/59=1.10 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +130% (need +50..+300), 1h +130% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $30,801 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 65/59=1.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.06 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 49.786%, max drawdown 0.0%, 30m change 42.416%, first touch TP, hypothetical exit TP 29.685% → WIN
