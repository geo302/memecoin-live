---
near_miss: "NM-1545"
symbol: "KATAKANA"
contract: "0x1a1e323D7A0d5108ec6994b5cC44D728ECb73D1a"
detected_at: "2026-12-17T18:00:30-05:00"
failed_check: "F4"
failed_detail: "buys/sells 96/78=1.23 (need >=2)"
margin_diff: -0.769
margin_diff_pct: -38.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.902
max_drawdown_pct: 0.0
chg_30m_pct: 2.79
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 0.754
hypothetical_outcome: "WIN"
smart_wallet_count: 31
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1545 KATAKANA

Coin: [[KATAKANA-1a1e3d1a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 96/78=1.23 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +230% (need +50..+300), 1h +230% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.03 (need >=0.82)
- [[Rule F3]] PASS: liq $40,255 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 96/78=1.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.5 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 9.902%, max drawdown 0.0%, 30m change 2.79%, first touch neither, hypothetical exit F6_TIME 0.754% → WIN
