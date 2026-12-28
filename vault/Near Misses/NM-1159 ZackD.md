---
near_miss: "NM-1159"
symbol: "ZackD"
contract: "0x020C8D4C4B7e5967D05BF7B2436E6F431451cFFA"
detected_at: "2026-12-16T16:40:44-05:00"
failed_check: "F4"
failed_detail: "buys/sells 89/84=1.06 (need >=2)"
margin_diff: -0.94
margin_diff_pct: -47.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 22.588
max_drawdown_pct: 0.0
chg_30m_pct: 22.588
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.16
hypothetical_outcome: "WIN"
smart_wallet_count: 41
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1159 ZackD

Coin: [[ZackD-020ccffa]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 89/84=1.06 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +169% (need +50..+300), 1h +169% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] PASS: liq $33,370 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 89/84=1.06 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.1 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 22.588%, max drawdown 0.0%, 30m change 22.588%, first touch TP, hypothetical exit TP 20.16% → WIN
