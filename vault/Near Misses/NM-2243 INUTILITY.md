---
near_miss: "NM-2243"
symbol: "INUTILITY"
contract: "0x6ba6c8D10443A7b5577CE59eEe2F0f0fB36AFa77"
detected_at: "2026-12-19T09:10:12-05:00"
failed_check: "F4"
failed_detail: "buys/sells 82/64=1.28 (need >=2)"
margin_diff: -0.719
margin_diff_pct: -35.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 33.891
max_drawdown_pct: 0.0
chg_30m_pct: 32.553
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 31.239
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2243 INUTILITY

Coin: [[INUTILITY-6ba6fa77]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 82/64=1.28 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +206% (need +50..+300), 1h +206% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] PASS: liq $41,055 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 82/64=1.28 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.46 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 33.891%, max drawdown 0.0%, 30m change 32.553%, first touch TP, hypothetical exit TP 31.239% → WIN
