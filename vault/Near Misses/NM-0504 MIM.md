---
near_miss: "NM-0504"
symbol: "MIM"
contract: "0x74b3F11E8ca99cEc4Dd886321BF4883Cf10194E1"
detected_at: "2026-12-12T16:10:53-05:00"
failed_check: "F1"
failed_detail: "5m +429% (need +50..+300), 1h +429% (need <= +3500)"
margin_diff: 129.0
margin_diff_pct: 43.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 18.43
max_drawdown_pct: -4.745
chg_30m_pct: 10.04
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -6.631
hypothetical_outcome: "LOSS"
smart_wallet_count: 26
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0504 MIM

Coin: [[MIM-74b394e1]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +429% (need +50..+300), 1h +429% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +429% (need +50..+300), 1h +429% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $21,891 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 58/28=2.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.08 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 18.43%, max drawdown -4.745%, 30m change 10.04%, first touch neither, hypothetical exit BREAKEVEN -6.631% → LOSS
