---
near_miss: "NM-0594"
symbol: "BRUME"
contract: "0x772c66a20f4b9609b388cA42A59971e18cB96003"
detected_at: "2026-12-13T06:44:59-05:00"
failed_check: "F1"
failed_detail: "5m +440% (need +50..+300), 1h +440% (need <= +3500)"
margin_diff: 140.0
margin_diff_pct: 46.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 27.971
max_drawdown_pct: -12.346
chg_30m_pct: 27.971
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -14.081
hypothetical_outcome: "LOSS"
smart_wallet_count: 25
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0594 BRUME

Coin: [[BRUME-772c6003]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +440% (need +50..+300), 1h +440% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +440% (need +50..+300), 1h +440% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $22,295 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 54/27=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.94 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 27.971%, max drawdown -12.346%, 30m change 27.971%, first touch SL, hypothetical exit STOP -14.081% → LOSS
