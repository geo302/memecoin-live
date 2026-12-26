---
near_miss: "NM-1490"
symbol: "AssCoin"
contract: "0xcdda1230F1b44b41f0D33fe30E3EE99c30d692FB"
detected_at: "2026-12-17T14:50:51-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/63=1.25 (need >=2)"
margin_diff: -0.746
margin_diff_pct: -37.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 21.64
max_drawdown_pct: 0.0
chg_30m_pct: 21.64
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.232
hypothetical_outcome: "WIN"
smart_wallet_count: 41
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1490 AssCoin

Coin: [[AssCoin-cdda92fb]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/63=1.25 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +207% (need +50..+300), 1h +207% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $39,257 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/63=1.25 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.4 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 21.64%, max drawdown 0.0%, 30m change 21.64%, first touch TP, hypothetical exit TP 19.232% → WIN
