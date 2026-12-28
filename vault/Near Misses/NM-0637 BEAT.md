---
near_miss: "NM-0637"
symbol: "BEAT"
contract: "0x74f3EFd7634a6867029e6e4632cd38f3f473D8Aa"
detected_at: "2026-12-13T13:16:49-05:00"
failed_check: "F4"
failed_detail: "buys/sells 83/49=1.69 (need >=2)"
margin_diff: -0.306
margin_diff_pct: -15.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 2.412
max_drawdown_pct: 0.0
chg_30m_pct: 2.412
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 0.384
hypothetical_outcome: "WIN"
smart_wallet_count: 28
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0637 BEAT

Coin: [[BEAT-74f3d8aa]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 83/49=1.69 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +190% (need +50..+300), 1h +592% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.51 (need >=0.82)
- [[Rule F3]] PASS: liq $25,255 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 83/49=1.69 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.9 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [top10 30.9%, hp no; not reported (non-blocking): GoPlus taxes]

## 30-minute tracking
status done, max gain 2.412%, max drawdown 0.0%, 30m change 2.412%, first touch neither, hypothetical exit F6_TIME 0.384% → WIN
