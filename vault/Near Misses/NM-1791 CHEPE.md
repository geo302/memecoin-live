---
near_miss: "NM-1791"
symbol: "CHEPE"
contract: "0x087FAd6B7794B8892A6b3b72c47Ec1273a07fA76"
detected_at: "2026-12-18T11:20:53-05:00"
failed_check: "F4"
failed_detail: "buys/sells 91/88=1.03 (need >=2)"
margin_diff: -0.966
margin_diff_pct: -48.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -11.053
chg_30m_pct: -3.819
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -12.815
hypothetical_outcome: "LOSS"
smart_wallet_count: 19
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1791 CHEPE

Coin: [[CHEPE-087ffa76]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 91/88=1.03 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +208% (need +50..+300), 1h +208% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.15 (need >=0.82)
- [[Rule F3]] PASS: liq $39,365 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 91/88=1.03 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.22 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -11.053%, 30m change -3.819%, first touch SL, hypothetical exit STOP -12.815% → LOSS
