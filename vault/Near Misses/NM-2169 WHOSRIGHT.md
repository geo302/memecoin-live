---
near_miss: "NM-2169"
symbol: "WHOSRIGHT"
contract: "0xF6200Cbb411066800c3634f7C3273C8d94b03F26"
detected_at: "2026-12-19T05:49:59-05:00"
failed_check: "F4"
failed_detail: "buys/sells 61/59=1.03 (need >=2)"
margin_diff: -0.966
margin_diff_pct: -48.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 44.258
max_drawdown_pct: 0.0
chg_30m_pct: 44.258
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 41.402
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2169 WHOSRIGHT

Coin: [[WHOSRIGHT-f6203f26]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 61/59=1.03 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +103% (need +50..+300), 1h +103% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] PASS: liq $33,512 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 61/59=1.03 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.04 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 44.258%, max drawdown 0.0%, 30m change 44.258%, first touch TP, hypothetical exit TP 41.402% → WIN
