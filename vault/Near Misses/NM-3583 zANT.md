---
near_miss: "NM-3583"
symbol: "zANT"
contract: "0x8F35FA4E182F80277715d6Aaaed2193Acfe368fE"
detected_at: "2026-12-22T15:50:12-05:00"
failed_check: "F4"
failed_detail: "buys/sells 88/78=1.13 (need >=2)"
margin_diff: -0.872
margin_diff_pct: -43.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 18.147
max_drawdown_pct: -100.0
chg_30m_pct: -100.0
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -100.0
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3583 zANT

Coin: [[zANT-8f3568fe]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 88/78=1.13 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +223% (need +50..+300), 1h +223% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.16 (need >=0.82)
- [[Rule F3]] PASS: liq $40,857 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 88/78=1.13 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.41 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 18.147%, max drawdown -100.0%, 30m change -100.0%, first touch SL, hypothetical exit BREAKEVEN -100.0% → LOSS
