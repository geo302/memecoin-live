---
near_miss: "NM-0686"
symbol: "FEELESS"
contract: "0xc463e33310c1dB00485a70C113378CA4576fDb14"
detected_at: "2026-12-14T02:15:21-05:00"
failed_check: "F4"
failed_detail: "buys/sells 89/55=1.62 (need >=2)"
margin_diff: -0.382
margin_diff_pct: -19.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.091
max_drawdown_pct: -9.963
chg_30m_pct: -1.188
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -11.746
hypothetical_outcome: "LOSS"
smart_wallet_count: 21
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0686 FEELESS

Coin: [[FEELESS-c463db14]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 89/55=1.62 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +50.03% (need +50..+300), 1h +597% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.51 (need >=0.82)
- [[Rule F3]] PASS: liq $25,567 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 89/55=1.62 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.75 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.091%, max drawdown -9.963%, 30m change -1.188%, first touch SL, hypothetical exit STOP -11.746% → LOSS
