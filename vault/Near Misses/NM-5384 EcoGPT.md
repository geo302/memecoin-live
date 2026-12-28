---
near_miss: "NM-5384"
symbol: "EcoGPT"
contract: "0x8BEfA59A9c0Bfb1aD7449445D20baecA473d77e8"
detected_at: "2026-12-27T02:53:44-05:00"
failed_check: "F4"
failed_detail: "buys/sells 97/89=1.09 (need >=2)"
margin_diff: -0.91
margin_diff_pct: -45.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 51.618
max_drawdown_pct: 0.0
chg_30m_pct: 37.648
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 48.616
hypothetical_outcome: "WIN"
smart_wallet_count: 25
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-5384 EcoGPT

Coin: [[EcoGPT-8bef77e8]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 97/89=1.09 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +112% (need +50..+300), 1h +112% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.05 (need >=0.82)
- [[Rule F3]] PASS: liq $34,807 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 97/89=1.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.23 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 51.618%, max drawdown 0.0%, 30m change 37.648%, first touch TP, hypothetical exit TP 48.616% → WIN
