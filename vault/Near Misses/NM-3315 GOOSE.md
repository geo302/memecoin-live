---
near_miss: "NM-3315"
symbol: "GOOSE"
contract: "0xea7274E422e868701430954909b0a0bB98182335"
detected_at: "2026-12-21T23:18:04-05:00"
failed_check: "F1"
failed_detail: "5m +649% (need +50..+300), 1h +649% (need <= +3500)"
margin_diff: 349.0
margin_diff_pct: 116.33
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 91.947
max_drawdown_pct: 0.0
chg_30m_pct: 63.717
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.221
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-3315 GOOSE

Coin: [[GOOSE-ea722335]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +649% (need +50..+300), 1h +649% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +649% (need +50..+300), 1h +649% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $68,443 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 114/6=19.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 19.83 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 91.947%, max drawdown 0.0%, 30m change 63.717%, first touch TP, hypothetical exit TP 22.221% → WIN
