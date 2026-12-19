---
near_miss: "NM-1760"
symbol: "RTM"
contract: "0x3edC4935E7845e96Bb5409A82be0c24a0BCc9820"
detected_at: "2026-12-18T09:22:39-05:00"
failed_check: "F4"
failed_detail: "buys/sells 62/50=1.24 (need >=2)"
margin_diff: -0.76
margin_diff_pct: -38.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 32.644
max_drawdown_pct: -14.406
chg_30m_pct: 26.897
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -16.101
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1760 RTM

Coin: [[RTM-3edc9820]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 62/50=1.24 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +143% (need +50..+300), 1h +143% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $33,506 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 62/50=1.24 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.32 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 32.644%, max drawdown -14.406%, 30m change 26.897%, first touch SL, hypothetical exit STOP -16.101% → LOSS
