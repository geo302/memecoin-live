---
near_miss: "NM-2018"
symbol: "Santa"
contract: "0xCF42CEF3975775E10863ad2E454f4413e3D6EB28"
detected_at: "2026-12-18T22:46:45-05:00"
failed_check: "F4"
failed_detail: "buys/sells 122/72=1.69 (need >=2)"
margin_diff: -0.306
margin_diff_pct: -15.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -12.802
chg_30m_pct: -11.997
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -14.529
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2018 Santa

Coin: [[Santa-cf42eb28]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 122/72=1.69 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +240% (need +50..+300), 1h +654% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.61 (need >=0.82)
- [[Rule F3]] PASS: liq $27,858 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 122/72=1.69 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.0 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -12.802%, 30m change -11.997%, first touch SL, hypothetical exit STOP -14.529% → LOSS
