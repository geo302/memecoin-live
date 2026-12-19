---
near_miss: "NM-0976"
symbol: "Achi"
contract: "0x0816F5f916a7f36ffF2530424954f774fE383c0C"
detected_at: "2026-12-16T01:50:32-05:00"
failed_check: "F4"
failed_detail: "buys/sells 82/77=1.06 (need >=2)"
margin_diff: -0.935
margin_diff_pct: -46.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 5.686
max_drawdown_pct: -11.248
chg_30m_pct: 5.686
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -13.006
hypothetical_outcome: "LOSS"
smart_wallet_count: 25
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0976 Achi

Coin: [[Achi-08163c0c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 82/77=1.06 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +209% (need +50..+300), 1h +209% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $36,792 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 82/77=1.06 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.02 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 5.686%, max drawdown -11.248%, 30m change 5.686%, first touch SL, hypothetical exit STOP -13.006% → LOSS
