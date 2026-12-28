---
near_miss: "NM-2669"
symbol: "ZENITH"
contract: "0x0D6506c25d888D90f08185892C6d882dbF6c5a89"
detected_at: "2026-12-20T07:36:45-05:00"
failed_check: "F4"
failed_detail: "buys/sells 88/72=1.22 (need >=2)"
margin_diff: -0.778
margin_diff_pct: -38.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 13.302
max_drawdown_pct: 0.0
chg_30m_pct: 1.893
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -0.125
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2669 ZENITH

Coin: [[ZENITH-0d655a89]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 88/72=1.22 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +226% (need +50..+300), 1h +226% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $42,176 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 88/72=1.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.36 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 13.302%, max drawdown 0.0%, 30m change 1.893%, first touch neither, hypothetical exit BREAKEVEN -0.125% → LOSS
