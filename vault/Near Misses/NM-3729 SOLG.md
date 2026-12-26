---
near_miss: "NM-3729"
symbol: "SOLG"
contract: "0xfcc6358016e750948f15e0688b921da9Ee80277A"
detected_at: "2026-12-23T00:53:58-05:00"
failed_check: "F4"
failed_detail: "buys/sells 90/70=1.29 (need >=2)"
margin_diff: -0.714
margin_diff_pct: -35.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 17.524
max_drawdown_pct: -4.019
chg_30m_pct: 17.524
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 15.197
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3729 SOLG

Coin: [[SOLG-fcc6277a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 90/70=1.29 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +226% (need +50..+300), 1h +226% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.20 (need >=0.82)
- [[Rule F3]] PASS: liq $41,321 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 90/70=1.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.77 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 17.524%, max drawdown -4.019%, 30m change 17.524%, first touch neither, hypothetical exit TIME_30M 15.197% → WIN
