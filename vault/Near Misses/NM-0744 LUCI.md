---
near_miss: "NM-0744"
symbol: "LUCI"
contract: "0xbEC92050853B50a3d397f5272B0687a850497a54"
detected_at: "2026-12-15T06:47:13-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/62=1.16 (need >=2)"
margin_diff: -0.839
margin_diff_pct: -41.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 6.447
max_drawdown_pct: 0.0
chg_30m_pct: 6.293
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 4.188
hypothetical_outcome: "WIN"
smart_wallet_count: 14
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0744 LUCI

Coin: [[LUCI-bec97a54]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/62=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +150% (need +50..+300), 1h +150% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $32,994 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/62=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.17 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 6.447%, max drawdown 0.0%, 30m change 6.293%, first touch neither, hypothetical exit F6_TIME 4.188% → WIN
