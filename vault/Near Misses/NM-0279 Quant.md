---
near_miss: "NM-0279"
symbol: "Quant"
contract: "0xbA336e1E198c9D3CBFE0f3A3ABF31551cC57C201"
detected_at: "2026-12-08T10:25:27-05:00"
failed_check: "F4"
failed_detail: "buys/sells 942/658=1.43 (need >=2)"
margin_diff: -0.568
margin_diff_pct: -28.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 45.392
max_drawdown_pct: -32.91
chg_30m_pct: -9.776
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -15.623
hypothetical_outcome: "LOSS"
smart_wallet_count: 23
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0279 Quant

Coin: [[Quant-ba33c201]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 942/658=1.43 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +197% (need +50..+300), 1h +767% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 4.69 (need >=0.82)
- [[Rule F3]] PASS: liq $25,177 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 942/658=1.43 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.86 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 45.392%, max drawdown -32.91%, 30m change -9.776%, first touch SL, hypothetical exit STOP -15.623% → LOSS
