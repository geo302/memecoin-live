---
near_miss: "NM-2429"
symbol: "OSTR"
contract: "0x73054be6B31bf166BD07e9eEeb0209943d8da5D2"
detected_at: "2026-12-19T18:44:38-05:00"
failed_check: "F4"
failed_detail: "buys/sells 88/81=1.09 (need >=2)"
margin_diff: -0.914
margin_diff_pct: -45.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 4.819
max_drawdown_pct: 0.0
chg_30m_pct: 0.838
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.159
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2429 OSTR

Coin: [[OSTR-7305a5d2]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 88/81=1.09 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +225% (need +50..+300), 1h +225% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.04 (need >=0.82)
- [[Rule F3]] PASS: liq $42,384 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 88/81=1.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.21 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 4.819%, max drawdown 0.0%, 30m change 0.838%, first touch neither, hypothetical exit F6_TIME -1.159% → LOSS
