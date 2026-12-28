---
near_miss: "NM-1480"
symbol: "AssCoin"
contract: "0x1Ce4C16728003770fC9b014cAB704C322C4563c8"
detected_at: "2026-12-17T14:16:29-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/70=1.13 (need >=2)"
margin_diff: -0.871
margin_diff_pct: -43.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 12.972
max_drawdown_pct: 0.0
chg_30m_pct: 12.972
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 10.735
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1480 AssCoin

Coin: [[AssCoin-1ce463c8]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/70=1.13 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +217% (need +50..+300), 1h +217% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $39,853 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/70=1.13 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.12 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 12.972%, max drawdown 0.0%, 30m change 12.972%, first touch neither, hypothetical exit TIME_30M 10.735% → WIN
