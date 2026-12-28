---
near_miss: "NM-2512"
symbol: "INSTAR"
contract: "0x7955191f11e62F2C0B202a1f72e3De44e3c5c696"
detected_at: "2026-12-19T22:50:03-05:00"
failed_check: "F4"
failed_detail: "buys/sells 67/56=1.20 (need >=2)"
margin_diff: -0.804
margin_diff_pct: -40.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 34.463
max_drawdown_pct: 0.0
chg_30m_pct: 23.583
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.008
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2512 INSTAR

Coin: [[INSTAR-7955c696]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 67/56=1.20 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +165% (need +50..+300), 1h +165% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $37,776 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 67/56=1.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.24 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 34.463%, max drawdown 0.0%, 30m change 23.583%, first touch TP, hypothetical exit TP 21.008% → WIN
