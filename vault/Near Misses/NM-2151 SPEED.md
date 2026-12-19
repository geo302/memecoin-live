---
near_miss: "NM-2151"
symbol: "SPEED"
contract: "0xA94Fb9A6d8Eb1C032a1836e0060CE7c8991b0146"
detected_at: "2026-12-19T04:59:52-05:00"
failed_check: "F4"
failed_detail: "buys/sells 64/55=1.16 (need >=2)"
margin_diff: -0.836
margin_diff_pct: -41.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 53.599
max_drawdown_pct: 0.0
chg_30m_pct: 43.746
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 50.557
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2151 SPEED

Coin: [[SPEED-a94f0146]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 64/55=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +143% (need +50..+300), 1h +143% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $36,763 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 64/55=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.16 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 53.599%, max drawdown 0.0%, 30m change 43.746%, first touch TP, hypothetical exit TP 50.557% → WIN
