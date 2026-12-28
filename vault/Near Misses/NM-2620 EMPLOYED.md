---
near_miss: "NM-2620"
symbol: "EMPLOYED"
contract: "0x70915B0b4E7c7dDdb25DBaA70d7Ed5f9b4465CEF"
detected_at: "2026-12-20T04:30:37-05:00"
failed_check: "F4"
failed_detail: "buys/sells 58/49=1.18 (need >=2)"
margin_diff: -0.816
margin_diff_pct: -40.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 35.614
max_drawdown_pct: 0.0
chg_30m_pct: 35.614
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.262
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2620 EMPLOYED

Coin: [[EMPLOYED-70915cef]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 58/49=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +108% (need +50..+300), 1h +108% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $33,637 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 58/49=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.19 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 35.614%, max drawdown 0.0%, 30m change 35.614%, first touch TP, hypothetical exit TP 22.262% → WIN
