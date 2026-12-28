---
near_miss: "NM-3444"
symbol: "BUNK"
contract: "0x7B8c2a32EEA3BDC29ecCBe52B152CE17bA9Df905"
detected_at: "2026-12-22T06:24:51-05:00"
failed_check: "F4"
failed_detail: "buys/sells 71/63=1.13 (need >=2)"
margin_diff: -0.873
margin_diff_pct: -43.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 33.398
max_drawdown_pct: 0.0
chg_30m_pct: 33.398
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 30.756
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3444 BUNK

Coin: [[BUNK-7b8cf905]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 71/63=1.13 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +180% (need +50..+300), 1h +180% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $37,103 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 71/63=1.13 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.18 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 33.398%, max drawdown 0.0%, 30m change 33.398%, first touch TP, hypothetical exit TP 30.756% → WIN
