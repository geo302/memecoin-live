---
near_miss: "NM-1919"
symbol: "TRD"
contract: "0x0e6f647E981A73110F21A7043D4cFaAd3D8bF4d2"
detected_at: "2026-12-18T17:24:08-05:00"
failed_check: "F4"
failed_detail: "buys/sells 84/70=1.20 (need >=2)"
margin_diff: -0.8
margin_diff_pct: -40.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 24.463
max_drawdown_pct: 0.0
chg_30m_pct: 24.463
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.185
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1919 TRD

Coin: [[TRD-0e6ff4d2]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 84/70=1.20 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +194% (need +50..+300), 1h +194% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.03 (need >=0.82)
- [[Rule F3]] PASS: liq $39,111 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 84/70=1.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.43 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 24.463%, max drawdown 0.0%, 30m change 24.463%, first touch TP, hypothetical exit TP 20.185% → WIN
