---
near_miss: "NM-3989"
symbol: "ANTSCI"
contract: "0xD84935600c39F8eCbf4005d7A061A4c0aDb8E585"
detected_at: "2026-12-23T17:22:37-05:00"
failed_check: "F4"
failed_detail: "buys/sells 215/154=1.40 (need >=2)"
margin_diff: -0.604
margin_diff_pct: -30.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 8.615
max_drawdown_pct: -9.741
chg_30m_pct: -9.741
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -11.528
hypothetical_outcome: "LOSS"
smart_wallet_count: 80
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3989 ANTSCI

Coin: [[ANTSCI-d849e585]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 215/154=1.40 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +66.77% (need +50..+300), 1h +124% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.74 (need >=0.82)
- [[Rule F3]] PASS: liq $82,895 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 215/154=1.40 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.53 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 8.615%, max drawdown -9.741%, 30m change -9.741%, first touch SL, hypothetical exit STOP -11.528% → LOSS
