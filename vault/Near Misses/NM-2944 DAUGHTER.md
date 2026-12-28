---
near_miss: "NM-2944"
symbol: "DAUGHTER"
contract: "0xD141e009C7a26EbBC98fd0D05C22c8637d1FB64F"
detected_at: "2026-12-20T21:25:32-05:00"
failed_check: "F4"
failed_detail: "buys/sells 83/66=1.26 (need >=2)"
margin_diff: -0.742
margin_diff_pct: -37.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 24.298
max_drawdown_pct: 0.0
chg_30m_pct: 16.59
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.837
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2944 DAUGHTER

Coin: [[DAUGHTER-d141b64f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 83/66=1.26 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +168% (need +50..+300), 1h +168% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.09 (need >=0.82)
- [[Rule F3]] PASS: liq $37,377 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 83/66=1.26 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.61 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 24.298%, max drawdown 0.0%, 30m change 16.59%, first touch TP, hypothetical exit TP 21.837% → WIN
