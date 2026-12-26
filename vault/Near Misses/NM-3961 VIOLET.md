---
near_miss: "NM-3961"
symbol: "VIOLET"
contract: "0xfFb673244Cfb3B38558c75028Bf1878aBB78F68b"
detected_at: "2026-12-23T15:35:25-05:00"
failed_check: "F4"
failed_detail: "buys/sells 71/55=1.29 (need >=2)"
margin_diff: -0.709
margin_diff_pct: -35.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 19.304
max_drawdown_pct: 0.0
chg_30m_pct: 17.845
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 15.512
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3961 VIOLET

Coin: [[VIOLET-ffb6f68b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 71/55=1.29 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +212% (need +50..+300), 1h +212% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $40,352 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 71/55=1.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.45 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 19.304%, max drawdown 0.0%, 30m change 17.845%, first touch neither, hypothetical exit TIME_30M 15.512% → WIN
