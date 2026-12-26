---
near_miss: "NM-3002"
symbol: "Grem"
contract: "0x7F6dCb098686f0D623CF4F8938bB9b6fB70cC8b4"
detected_at: "2026-12-21T01:45:20-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/71=1.01 (need >=2)"
margin_diff: -0.986
margin_diff_pct: -49.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 37.674
max_drawdown_pct: 0.0
chg_30m_pct: 37.674
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 24.512
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3002 Grem

Coin: [[Grem-7f6dc8b4]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/71=1.01 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +114% (need +50..+300), 1h +114% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.01 (need >=0.82)
- [[Rule F3]] PASS: liq $33,424 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/71=1.01 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.04 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 37.674%, max drawdown 0.0%, 30m change 37.674%, first touch TP, hypothetical exit TP 24.512% → WIN
