---
near_miss: "NM-3074"
symbol: "Pochi"
contract: "0x167CE99Bf23ecA3af88c72807a484528F1726fAd"
detected_at: "2026-12-21T07:40:11-05:00"
failed_check: "F4"
failed_detail: "buys/sells 69/65=1.06 (need >=2)"
margin_diff: -0.938
margin_diff_pct: -46.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 30.583
max_drawdown_pct: 0.0
chg_30m_pct: 30.583
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 27.997
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3074 Pochi

Coin: [[Pochi-167c6fad]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 69/65=1.06 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +172% (need +50..+300), 1h +172% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.00 (need >=0.82)
- [[Rule F3]] PASS: liq $37,045 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 69/65=1.06 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.13 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 30.583%, max drawdown 0.0%, 30m change 30.583%, first touch TP, hypothetical exit TP 27.997% → WIN
