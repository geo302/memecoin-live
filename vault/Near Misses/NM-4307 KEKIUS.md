---
near_miss: "NM-4307"
symbol: "KEKIUS"
contract: "0x74F1c2D60Ba0AC8228af7d0566b6E5a4B453f08A"
detected_at: "2026-12-24T11:43:14-05:00"
failed_check: "F4"
failed_detail: "buys/sells 78/65=1.20 (need >=2)"
margin_diff: -0.8
margin_diff_pct: -40.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 4.524
max_drawdown_pct: -7.5
chg_30m_pct: 4.524
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 2.454
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4307 KEKIUS

Coin: [[KEKIUS-74f1f08a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 78/65=1.20 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +182% (need +50..+300), 1h +182% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.13 (need >=0.82)
- [[Rule F3]] PASS: liq $39,982 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 78/65=1.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.53 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 4.524%, max drawdown -7.5%, 30m change 4.524%, first touch neither, hypothetical exit F6_TIME 2.454% → WIN
