---
near_miss: "NM-0955"
symbol: "Achi"
contract: "0xE70eC3474B0D9be99dfdD8800eD2928381bc6C34"
detected_at: "2026-12-16T00:20:40-05:00"
failed_check: "F4"
failed_detail: "buys/sells 91/86=1.06 (need >=2)"
margin_diff: -0.942
margin_diff_pct: -47.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 12.958
max_drawdown_pct: -15.07
chg_30m_pct: 12.958
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -16.752
hypothetical_outcome: "LOSS"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0955 Achi

Coin: [[Achi-e70e6c34]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 91/86=1.06 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +168% (need +50..+300), 1h +168% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.07 (need >=0.82)
- [[Rule F3]] PASS: liq $34,671 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 91/86=1.06 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.19 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 12.958%, max drawdown -15.07%, 30m change 12.958%, first touch SL, hypothetical exit STOP -16.752% → LOSS
