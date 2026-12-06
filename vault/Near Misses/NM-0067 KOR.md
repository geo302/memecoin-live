---
near_miss: "NM-0067"
symbol: "KOR"
contract: "0xb752A8Af43D9473398Dd602F312ae1C82E320b07"
detected_at: "2026-11-29T00:10:19-05:00"
failed_check: "F4"
failed_detail: "buys/sells 187/128=1.46 (need >=2)"
margin_diff: -0.539
margin_diff_pct: -26.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 40.587
max_drawdown_pct: -24.187
chg_30m_pct: 21.465
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -12.697
hypothetical_outcome: "LOSS"
smart_wallet_count: 80
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0067 KOR

Coin: [[KOR-b7520b07]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 187/128=1.46 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +50.71% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 1.32 (need >=0.82)
- [[Rule F3]] PASS: liq $39,393 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 187/128=1.46 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.24 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 40.587%, max drawdown -24.187%, 30m change 21.465%, first touch SL, hypothetical exit STOP -12.697% → LOSS
