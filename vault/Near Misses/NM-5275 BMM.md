---
near_miss: "NM-5275"
symbol: "BMM"
contract: "0x7B3a8D6cA864f7E689fB8dAd1665fd589f12abc9"
detected_at: "2026-12-26T19:33:08-05:00"
failed_check: "F3"
failed_detail: "liq $17,212 (need >=$20,000; filter (c) >=$20,000 FAIL)"
margin_diff: -2788
margin_diff_pct: -13.94
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 56.499
max_drawdown_pct: 0.0
chg_30m_pct: 56.499
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 36.825
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F3", "win"]
---
# Near miss NM-5275 BMM

Coin: [[BMM-7b3aabc9]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $17,212 (need >=$20,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +180% (need +50..+300), 1h +180% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] FAIL: liq $17,212 (need >=$20,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 53/18=2.94 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.77 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 56.499%, max drawdown 0.0%, 30m change 56.499%, first touch TP, hypothetical exit TP 36.825% → WIN
