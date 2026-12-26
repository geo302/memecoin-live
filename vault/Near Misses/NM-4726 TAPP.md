---
near_miss: "NM-4726"
symbol: "TAPP"
contract: "0x0660cf999bd60CBFCF4D1Bf9bEb8e2Ab3fF92deC"
detected_at: "2026-12-25T13:24:09-05:00"
failed_check: "F4"
failed_detail: "buys/sells 93/70=1.33 (need >=2)"
margin_diff: -0.671
margin_diff_pct: -33.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 25.024
max_drawdown_pct: 0.0
chg_30m_pct: 24.55
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.548
hypothetical_outcome: "WIN"
smart_wallet_count: 10
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4726 TAPP

Coin: [[TAPP-06602dec]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 93/70=1.33 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +256% (need +50..+300), 1h +256% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.20 (need >=0.82)
- [[Rule F3]] PASS: liq $44,710 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 93/70=1.33 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.86 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 25.024%, max drawdown 0.0%, 30m change 24.55%, first touch TP, hypothetical exit TP 22.548% → WIN
