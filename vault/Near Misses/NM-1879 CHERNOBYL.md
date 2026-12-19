---
near_miss: "NM-1879"
symbol: "CHERNOBYL"
contract: "0x1a31431f83F3C92Cb4b1e909b03f64C752566717"
detected_at: "2026-12-18T15:30:58-05:00"
failed_check: "F4"
failed_detail: "buys/sells 101/90=1.12 (need >=2)"
margin_diff: -0.878
margin_diff_pct: -43.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 6.233
max_drawdown_pct: 0.0
chg_30m_pct: 6.233
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 4.129
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1879 CHERNOBYL

Coin: [[CHERNOBYL-1a316717]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 101/90=1.12 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +225% (need +50..+300), 1h +225% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.17 (need >=0.82)
- [[Rule F3]] PASS: liq $40,628 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 101/90=1.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.42 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 6.233%, max drawdown 0.0%, 30m change 6.233%, first touch neither, hypothetical exit F6_TIME 4.129% → WIN
