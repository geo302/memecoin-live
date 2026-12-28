---
near_miss: "NM-1501"
symbol: "Claude"
contract: "0x70F0F340645d0A41A9c78524B52224F7EbaB72c9"
detected_at: "2026-12-17T15:33:34-05:00"
failed_check: "F4"
failed_detail: "buys/sells 90/56=1.61 (need >=2)"
margin_diff: -0.393
margin_diff_pct: -19.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -4.437
chg_30m_pct: -1.863
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -3.807
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1501 Claude

Coin: [[Claude-70f072c9]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 90/56=1.61 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +222% (need +50..+300), 1h +615% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.35 (need >=0.82)
- [[Rule F3]] PASS: liq $25,953 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 90/56=1.61 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.57 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -4.437%, 30m change -1.863%, first touch neither, hypothetical exit F6_TIME -3.807% → LOSS
