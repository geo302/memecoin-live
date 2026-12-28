---
near_miss: "NM-3126"
symbol: "ODDKIN"
contract: "0xca815b6fb549290a446eeC3ee25801B93415078F"
detected_at: "2026-12-21T11:10:22-05:00"
failed_check: "F4"
failed_detail: "buys/sells 493/289=1.71 (need >=2)"
margin_diff: -0.294
margin_diff_pct: -14.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1.25
max_drawdown_pct: -29.883
chg_30m_pct: -19.883
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -15.19
hypothetical_outcome: "LOSS"
smart_wallet_count: 80
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3126 ODDKIN

Coin: [[ODDKIN-ca81078f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 493/289=1.71 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +57.85% (need +50..+300), 1h +1631% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 3.01 (need >=0.82)
- [[Rule F3]] PASS: liq $108,358 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 493/289=1.71 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.41 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 1.25%, max drawdown -29.883%, 30m change -19.883%, first touch SL, hypothetical exit STOP -15.19% → LOSS
