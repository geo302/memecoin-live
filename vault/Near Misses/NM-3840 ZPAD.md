---
near_miss: "NM-3840"
symbol: "ZPAD"
contract: "0xAaa5104b2964DA716A8D2EC101257c4A77A860E9"
detected_at: "2026-12-23T07:53:47-05:00"
failed_check: "F4"
failed_detail: "buys/sells 86/73=1.18 (need >=2)"
margin_diff: -0.822
margin_diff_pct: -41.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 4.986
max_drawdown_pct: 0.0
chg_30m_pct: 4.986
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 2.907
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3840 ZPAD

Coin: [[ZPAD-aaa560e9]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 86/73=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +215% (need +50..+300), 1h +215% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $40,669 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 86/73=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.3 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [top10 7.5%, hp no; not reported (non-blocking): GoPlus taxes]

## 30-minute tracking
status done, max gain 4.986%, max drawdown 0.0%, 30m change 4.986%, first touch neither, hypothetical exit F6_TIME 2.907% → WIN
