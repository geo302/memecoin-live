---
near_miss: "NM-2754"
symbol: "NISEAI"
contract: "0x2ba858B6DbE7b81d04Cc420b883847f21EDE9660"
detected_at: "2026-12-20T11:44:37-05:00"
failed_check: "F4"
failed_detail: "buys/sells 133/108=1.23 (need >=2)"
margin_diff: -0.769
margin_diff_pct: -38.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -14.138
chg_30m_pct: -2.773
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -15.838
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2754 NISEAI

Coin: [[NISEAI-2ba89660]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 133/108=1.23 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +145% (need +50..+300), 1h +1031% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.70 (need >=0.82)
- [[Rule F3]] PASS: liq $33,674 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 133/108=1.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.16 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -14.138%, 30m change -2.773%, first touch SL, hypothetical exit STOP -15.838% → LOSS
