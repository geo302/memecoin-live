---
near_miss: "NM-3830"
symbol: "HIDN"
contract: "0xC6b667DE305Fc125E7d0A075E63F7B676Da83379"
detected_at: "2026-12-23T07:13:14-05:00"
failed_check: "F4"
failed_detail: "buys/sells 66/57=1.16 (need >=2)"
margin_diff: -0.842
margin_diff_pct: -42.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 35.073
max_drawdown_pct: 0.0
chg_30m_pct: 35.073
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 27.965
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3830 HIDN

Coin: [[HIDN-c6b63379]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 66/57=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +142% (need +50..+300), 1h +142% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] PASS: liq $36,290 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 66/57=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.29 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [top10 6.4%, hp no; not reported (non-blocking): GoPlus taxes]

## 30-minute tracking
status done, max gain 35.073%, max drawdown 0.0%, 30m change 35.073%, first touch TP, hypothetical exit TP 27.965% → WIN
