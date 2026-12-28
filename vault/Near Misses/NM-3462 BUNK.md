---
near_miss: "NM-3462"
symbol: "BUNK"
contract: "0x2904c5A95E3Aef7dEFa16D986Ab92573Bcc3Feb9"
detected_at: "2026-12-22T07:30:33-05:00"
failed_check: "F4"
failed_detail: "buys/sells 94/82=1.15 (need >=2)"
margin_diff: -0.854
margin_diff_pct: -42.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 27.284
max_drawdown_pct: 0.0
chg_30m_pct: 27.284
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 24.763
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3462 BUNK

Coin: [[BUNK-2904feb9]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 94/82=1.15 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +197% (need +50..+300), 1h +197% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.14 (need >=0.82)
- [[Rule F3]] PASS: liq $38,103 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 94/82=1.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.43 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 27.284%, max drawdown 0.0%, 30m change 27.284%, first touch TP, hypothetical exit TP 24.763% → WIN
