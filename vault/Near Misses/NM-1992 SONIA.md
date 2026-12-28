---
near_miss: "NM-1992"
symbol: "SONIA"
contract: "0xCf51656a5ef4974997F567c3B70Eb38C848b24B0"
detected_at: "2026-12-18T21:26:29-05:00"
failed_check: "F4"
failed_detail: "buys/sells 63/52=1.21 (need >=2)"
margin_diff: -0.788
margin_diff_pct: -39.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 27.707
max_drawdown_pct: -8.79
chg_30m_pct: 27.707
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 24.429
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1992 SONIA

Coin: [[SONIA-cf5124b0]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 63/52=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +167% (need +50..+300), 1h +167% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $38,508 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 63/52=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.26 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 27.707%, max drawdown -8.79%, 30m change 27.707%, first touch TP, hypothetical exit TP 24.429% → WIN
