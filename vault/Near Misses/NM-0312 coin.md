---
near_miss: "NM-0312"
symbol: "你好"
contract: "0xD4B73D75A29f9c669Db2413e6CFCaf8433D7A777"
detected_at: "2026-12-09T07:23:54-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.62 (need >=0.82)"
margin_diff: -0.199
margin_diff_pct: -24.27
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1.974
max_drawdown_pct: -4.047
chg_30m_pct: -0.79
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -2.754
hypothetical_outcome: "LOSS"
smart_wallet_count: 34
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-0312 coin

Coin: [[coin-d4b7a777]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.62 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +124% (need +50..+300), 1h +249% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.62 (need >=0.82)
- [[Rule F3]] PASS: liq $21,697 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 97/46=2.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.84 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 1.974%, max drawdown -4.047%, 30m change -0.79%, first touch neither, hypothetical exit F6_TIME -2.754% → LOSS
