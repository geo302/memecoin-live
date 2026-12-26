---
near_miss: "NM-1176"
symbol: "XingXing"
contract: "0x73D65DA866dBd232bd5dA6017Ee0715Ef211C9a0"
detected_at: "2026-12-16T18:10:18-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/67=1.18 (need >=2)"
margin_diff: -0.821
margin_diff_pct: -41.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 21.736
max_drawdown_pct: 0.0
chg_30m_pct: 17.73
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.325
hypothetical_outcome: "WIN"
smart_wallet_count: 21
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1176 XingXing

Coin: [[XingXing-73d6c9a0]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/67=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +164% (need +50..+300), 1h +164% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $33,168 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/67=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.3 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 21.736%, max drawdown 0.0%, 30m change 17.73%, first touch TP, hypothetical exit TP 19.325% → WIN
