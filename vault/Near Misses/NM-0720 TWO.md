---
near_miss: "NM-0720"
symbol: "TWO"
contract: "0x13e10C9494e2905b1a03F3B426B868847bf05b07"
detected_at: "2026-12-14T19:18:57-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.37 (need >=0.82)"
margin_diff: -0.446
margin_diff_pct: -54.39
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 107.346
max_drawdown_pct: -11.192
chg_30m_pct: 47.352
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -12.95
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-0720 TWO

Coin: [[TWO-13e15b07]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.37 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +127% (need +50..+300), 1h +127% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.37 (need >=0.82)
- [[Rule F3]] PASS: liq $28,065 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 26/13=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.37 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 107.346%, max drawdown -11.192%, 30m change 47.352%, first touch SL, hypothetical exit STOP -12.95% → LOSS
