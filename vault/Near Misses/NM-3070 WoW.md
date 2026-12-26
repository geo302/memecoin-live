---
near_miss: "NM-3070"
symbol: "WoW"
contract: "0x0892C4c7A496d34848b8649deCe9B75c26398BC7"
detected_at: "2026-12-21T07:20:09-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/66=1.20 (need >=2)"
margin_diff: -0.803
margin_diff_pct: -40.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.289
max_drawdown_pct: -19.25
chg_30m_pct: -19.25
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -20.849
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3070 WoW

Coin: [[WoW-08928bc7]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/66=1.20 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +219% (need +50..+300), 1h +219% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $40,110 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/66=1.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.32 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 9.289%, max drawdown -19.25%, 30m change -19.25%, first touch SL, hypothetical exit STOP -20.849% → LOSS
