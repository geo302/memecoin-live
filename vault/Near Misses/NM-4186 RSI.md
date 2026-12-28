---
near_miss: "NM-4186"
symbol: "RSI"
contract: "0x50aEC9E6B3e02cf79AF44d49487350f3CC68E55D"
detected_at: "2026-12-24T04:33:26-05:00"
failed_check: "F4"
failed_detail: "buys/sells 76/59=1.29 (need >=2)"
margin_diff: -0.712
margin_diff_pct: -35.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 43.32
max_drawdown_pct: -0.503
chg_30m_pct: 43.32
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.073
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4186 RSI

Coin: [[RSI-50aee55d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 76/59=1.29 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +203% (need +50..+300), 1h +203% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.04 (need >=0.82)
- [[Rule F3]] PASS: liq $41,121 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 76/59=1.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.62 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 43.32%, max drawdown -0.503%, 30m change 43.32%, first touch TP, hypothetical exit TP 22.073% → WIN
