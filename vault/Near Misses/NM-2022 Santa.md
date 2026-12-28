---
near_miss: "NM-2022"
symbol: "Santa"
contract: "0xba051480268a414817093B4011BdaE8D5a91De86"
detected_at: "2026-12-18T23:00:32-05:00"
failed_check: "F4"
failed_detail: "buys/sells 82/75=1.09 (need >=2)"
margin_diff: -0.907
margin_diff_pct: -45.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1.827
max_drawdown_pct: -1.002
chg_30m_pct: 1.827
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -0.19
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2022 Santa

Coin: [[Santa-ba05de86]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 82/75=1.09 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +190% (need +50..+300), 1h +190% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.01 (need >=0.82)
- [[Rule F3]] PASS: liq $39,878 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 82/75=1.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.19 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 1.827%, max drawdown -1.002%, 30m change 1.827%, first touch neither, hypothetical exit F6_TIME -0.19% → LOSS
