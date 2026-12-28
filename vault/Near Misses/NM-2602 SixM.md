---
near_miss: "NM-2602"
symbol: "SixM"
contract: "0xc808503aA25B0713B3483376405A657a347Dad25"
detected_at: "2026-12-20T03:35:48-05:00"
failed_check: "F4"
failed_detail: "buys/sells 126/96=1.31 (need >=2)"
margin_diff: -0.688
margin_diff_pct: -34.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 35.733
max_drawdown_pct: 0.0
chg_30m_pct: 24.889
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 33.046
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2602 SixM

Coin: [[SixM-c808ad25]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 126/96=1.31 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +143% (need +50..+300), 1h +588% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.07 (need >=0.82)
- [[Rule F3]] PASS: liq $26,439 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 126/96=1.31 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.69 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 35.733%, max drawdown 0.0%, 30m change 24.889%, first touch TP, hypothetical exit TP 33.046% → WIN
