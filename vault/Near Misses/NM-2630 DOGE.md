---
near_miss: "NM-2630"
symbol: "DOGE"
contract: "0x0C66D92f7bc5b7B63195204d37266Ef95d197C38"
detected_at: "2026-12-20T05:20:06-05:00"
failed_check: "F4"
failed_detail: "buys/sells 74/56=1.32 (need >=2)"
margin_diff: -0.679
margin_diff_pct: -33.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 11.18
max_drawdown_pct: -8.696
chg_30m_pct: 3.354
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 1.307
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2630 DOGE

Coin: [[DOGE-0c667c38]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 74/56=1.32 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +177% (need +50..+300), 1h +177% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $38,715 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 74/56=1.32 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.49 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 11.18%, max drawdown -8.696%, 30m change 3.354%, first touch neither, hypothetical exit TIME_30M 1.307% → WIN
