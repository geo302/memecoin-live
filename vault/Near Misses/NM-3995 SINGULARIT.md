---
near_miss: "NM-3995"
symbol: "SINGULARIT"
contract: "0x02A6c5f2fdCc5Fcfb133Bd152B432247e88C8d1d"
detected_at: "2026-12-23T17:35:58-05:00"
failed_check: "F4"
failed_detail: "buys/sells 59/47=1.26 (need >=2)"
margin_diff: -0.745
margin_diff_pct: -37.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 30.444
max_drawdown_pct: -0.416
chg_30m_pct: -0.416
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 27.861
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3995 SINGULARIT

Coin: [[SINGULARIT-02a68d1d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 59/47=1.26 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +151% (need +50..+300), 1h +151% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $36,389 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 59/47=1.26 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.37 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 30.444%, max drawdown -0.416%, 30m change -0.416%, first touch TP, hypothetical exit TP 27.861% → WIN
