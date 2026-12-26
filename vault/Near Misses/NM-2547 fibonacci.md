---
near_miss: "NM-2547"
symbol: "fibonacci"
contract: "0x499b894d7116af30b53dc39fe6053eCa337930b1"
detected_at: "2026-12-20T00:56:30-05:00"
failed_check: "F4"
failed_detail: "buys/sells 144/109=1.32 (need >=2)"
margin_diff: -0.679
margin_diff_pct: -33.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 3.412
max_drawdown_pct: 0.0
chg_30m_pct: 3.412
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 1.365
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2547 fibonacci

Coin: [[fibonacci-499b30b1]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 144/109=1.32 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +90.43% (need +50..+300), 1h +961% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.03 (need >=0.82)
- [[Rule F3]] PASS: liq $32,774 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 144/109=1.32 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.67 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 3.412%, max drawdown 0.0%, 30m change 3.412%, first touch neither, hypothetical exit F6_TIME 1.365% → WIN
