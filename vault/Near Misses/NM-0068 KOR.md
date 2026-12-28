---
near_miss: "NM-0068"
symbol: "KOR"
contract: "0xb752A8Af43D9473398Dd602F312ae1C82E320b07"
detected_at: "2026-11-29T00:49:33-05:00"
failed_check: "F4"
failed_detail: "buys/sells 480/347=1.38 (need >=2)"
margin_diff: -0.617
margin_diff_pct: -30.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 14.062
max_drawdown_pct: -21.511
chg_30m_pct: 9.56
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -16.139
hypothetical_outcome: "LOSS"
smart_wallet_count: 80
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0068 KOR

Coin: [[KOR-b7520b07]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 480/347=1.38 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +60.03% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 3.67 (need >=0.82)
- [[Rule F3]] PASS: liq $58,961 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 480/347=1.38 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.77 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 14.062%, max drawdown -21.511%, 30m change 9.56%, first touch SL, hypothetical exit STOP -16.139% → LOSS
