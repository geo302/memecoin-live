---
near_miss: "NM-0930"
symbol: "Freefall"
contract: "0x454e2f6b060f46600aaCF2794a3b0D89c3114354"
detected_at: "2026-12-15T22:20:22-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/64=1.23 (need >=2)"
margin_diff: -0.766
margin_diff_pct: -38.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 35.509
max_drawdown_pct: 0.0
chg_30m_pct: 27.739
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 32.826
hypothetical_outcome: "WIN"
smart_wallet_count: 16
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0930 Freefall

Coin: [[Freefall-454e4354]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/64=1.23 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +144% (need +50..+300), 1h +144% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] PASS: liq $32,931 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/64=1.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.45 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 35.509%, max drawdown 0.0%, 30m change 27.739%, first touch TP, hypothetical exit TP 32.826% → WIN
