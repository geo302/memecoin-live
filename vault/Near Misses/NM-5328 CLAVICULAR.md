---
near_miss: "NM-5328"
symbol: "CLAVICULAR"
contract: "0x140Ef8F859ca6bC042124b9F6c608159D23Bb6a2"
detected_at: "2026-12-26T23:02:43-05:00"
failed_check: "F3"
failed_detail: "liq $17,245 (need >=$20,000; filter (c) >=$20,000 FAIL)"
margin_diff: -2755
margin_diff_pct: -13.78
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 78.09
max_drawdown_pct: 0.0
chg_30m_pct: 78.09
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 74.563
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F3", "win"]
---
# Near miss NM-5328 CLAVICULAR

Coin: [[CLAVICULAR-140eb6a2]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $17,245 (need >=$20,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +182% (need +50..+300), 1h +182% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.23 (need >=0.82)
- [[Rule F3]] FAIL: liq $17,245 (need >=$20,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 66/24=2.75 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.73 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 78.09%, max drawdown 0.0%, 30m change 78.09%, first touch TP, hypothetical exit TP 74.563% → WIN
