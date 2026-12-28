---
near_miss: "NM-2845"
symbol: "FROGBOY"
contract: "0x100075206aeE64f604B6C203DDB91Ab6FdF9bcF3"
detected_at: "2026-12-20T15:30:09-05:00"
failed_check: "F4"
failed_detail: "buys/sells 77/67=1.15 (need >=2)"
margin_diff: -0.851
margin_diff_pct: -42.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 38.205
max_drawdown_pct: 0.0
chg_30m_pct: 38.205
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 26.672
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2845 FROGBOY

Coin: [[FROGBOY-1000bcf3]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 77/67=1.15 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +167% (need +50..+300), 1h +167% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $38,181 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 77/67=1.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.18 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 38.205%, max drawdown 0.0%, 30m change 38.205%, first touch TP, hypothetical exit TP 26.672% → WIN
