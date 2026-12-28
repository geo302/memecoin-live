---
near_miss: "NM-0949"
symbol: "JUMBO"
contract: "0xbBfa7E0C6afD1d878Bc9048593D6af1Eea3f6DB7"
detected_at: "2026-12-15T23:40:29-05:00"
failed_check: "F4"
failed_detail: "buys/sells 92/67=1.37 (need >=2)"
margin_diff: -0.627
margin_diff_pct: -31.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1.618
max_drawdown_pct: -0.899
chg_30m_pct: 1.618
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -0.394
hypothetical_outcome: "LOSS"
smart_wallet_count: 38
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0949 JUMBO

Coin: [[JUMBO-bbfa6db7]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 92/67=1.37 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +216% (need +50..+300), 1h +216% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $37,577 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 92/67=1.37 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.67 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 1.618%, max drawdown -0.899%, 30m change 1.618%, first touch neither, hypothetical exit F6_TIME -0.394% → LOSS
