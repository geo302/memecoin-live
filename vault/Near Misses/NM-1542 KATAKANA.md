---
near_miss: "NM-1542"
symbol: "KATAKANA"
contract: "0x5E529f9188323D1bF05E120ec4779fDD35FB69D9"
detected_at: "2026-12-17T17:51:09-05:00"
failed_check: "F4"
failed_detail: "buys/sells 63/53=1.19 (need >=2)"
margin_diff: -0.811
margin_diff_pct: -40.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 31.814
max_drawdown_pct: 0.0
chg_30m_pct: 31.814
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 29.204
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1542 KATAKANA

Coin: [[KATAKANA-5e5269d9]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 63/53=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +110% (need +50..+300), 1h +110% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $32,134 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 63/53=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.33 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 31.814%, max drawdown 0.0%, 30m change 31.814%, first touch TP, hypothetical exit TP 29.204% → WIN
