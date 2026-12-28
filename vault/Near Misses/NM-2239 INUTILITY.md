---
near_miss: "NM-2239"
symbol: "INUTILITY"
contract: "0x0738359569fA839F88fa568e6FB7AeC64FF7270b"
detected_at: "2026-12-19T09:01:01-05:00"
failed_check: "F4"
failed_detail: "buys/sells 99/91=1.09 (need >=2)"
margin_diff: -0.912
margin_diff_pct: -45.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 6.422
max_drawdown_pct: -11.549
chg_30m_pct: 6.422
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -13.3
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2239 INUTILITY

Coin: [[INUTILITY-0738270b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 99/91=1.09 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +216% (need +50..+300), 1h +216% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.12 (need >=0.82)
- [[Rule F3]] PASS: liq $41,736 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 99/91=1.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.29 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 6.422%, max drawdown -11.549%, 30m change 6.422%, first touch SL, hypothetical exit STOP -13.3% → LOSS
