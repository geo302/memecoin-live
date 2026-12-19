---
near_miss: "NM-0226"
symbol: "BSTONK"
contract: "0xC1C38ae93d17E769740170a72Aeb27223FEdb777"
detected_at: "2026-12-07T21:03:59-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.62 (need >=0.82)"
margin_diff: -0.201
margin_diff_pct: -24.51
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 4.695
max_drawdown_pct: 0.0
chg_30m_pct: 4.695
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 2.622
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0226 BSTONK

Coin: [[BSTONK-c1c3b777]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.62 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +99.7% (need +50..+300), 1h +242% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.62 (need >=0.82)
- [[Rule F3]] PASS: liq $21,152 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 93/43=2.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.94 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 4.695%, max drawdown 0.0%, 30m change 4.695%, first touch neither, hypothetical exit F6_TIME 2.622% → WIN
