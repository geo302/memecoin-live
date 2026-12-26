---
near_miss: "NM-3902"
symbol: "CHROME"
contract: "0x7177C15e54633eeC6E50395acE997Be9513DD2AF"
detected_at: "2026-12-23T11:56:56-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/61=1.30 (need >=2)"
margin_diff: -0.705
margin_diff_pct: -35.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 3.604
max_drawdown_pct: 0.0
chg_30m_pct: 3.604
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 1.552
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3902 CHROME

Coin: [[CHROME-7177d2af]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/61=1.30 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +194% (need +50..+300), 1h +194% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.03 (need >=0.82)
- [[Rule F3]] PASS: liq $38,818 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/61=1.30 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.62 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 3.604%, max drawdown 0.0%, 30m change 3.604%, first touch neither, hypothetical exit F6_TIME 1.552% → WIN
