---
near_miss: "NM-2987"
symbol: "Grinch"
contract: "0x54b478A56098cED1198C844d7f441b80eA6E47De"
detected_at: "2026-12-21T00:40:39-05:00"
failed_check: "F4"
failed_detail: "buys/sells 90/80=1.12 (need >=2)"
margin_diff: -0.875
margin_diff_pct: -43.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -9.981
chg_30m_pct: -5.207
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -11.763
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2987 Grinch

Coin: [[Grinch-54b447de]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 90/80=1.12 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +266% (need +50..+300), 1h +266% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $43,391 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 90/80=1.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.2 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -9.981%, 30m change -5.207%, first touch SL, hypothetical exit STOP -11.763% → LOSS
