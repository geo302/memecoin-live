---
near_miss: "NM-0938"
symbol: "Achi"
contract: "0x3BfCdA1084477289022C76507A44Edb525EAF30c"
detected_at: "2026-12-15T22:50:24-05:00"
failed_check: "F4"
failed_detail: "buys/sells 86/70=1.23 (need >=2)"
margin_diff: -0.771
margin_diff_pct: -38.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.259
max_drawdown_pct: -5.163
chg_30m_pct: -5.163
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -7.041
hypothetical_outcome: "LOSS"
smart_wallet_count: 13
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0938 Achi

Coin: [[Achi-3bfcf30c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 86/70=1.23 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +239% (need +50..+300), 1h +239% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $38,774 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 86/70=1.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.35 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 9.259%, max drawdown -5.163%, 30m change -5.163%, first touch neither, hypothetical exit F6_TIME -7.041% → LOSS
