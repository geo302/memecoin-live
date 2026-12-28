---
near_miss: "NM-2891"
symbol: "InkLaunch"
contract: "0xDACecce8D2b979b1b6b5b51Bb639E146253e90d4"
detected_at: "2026-12-20T18:05:39-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/67=1.07 (need >=2)"
margin_diff: -0.925
margin_diff_pct: -46.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 42.296
max_drawdown_pct: 0.0
chg_30m_pct: 40.634
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 39.478
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2891 InkLaunch

Coin: [[InkLaunch-dace90d4]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/67=1.07 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +130% (need +50..+300), 1h +130% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] PASS: liq $34,900 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/67=1.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.13 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 42.296%, max drawdown 0.0%, 30m change 40.634%, first touch TP, hypothetical exit TP 39.478% → WIN
