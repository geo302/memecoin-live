---
near_miss: "NM-3146"
symbol: "Bears"
contract: "0xa4886cAb3c55f4d612d1621A1AB75aecbDFdbE16"
detected_at: "2026-12-21T12:20:23-05:00"
failed_check: "F4"
failed_detail: "buys/sells 138/130=1.06 (need >=2)"
margin_diff: -0.938
margin_diff_pct: -46.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 40.725
max_drawdown_pct: 0.0
chg_30m_pct: 40.725
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 37.938
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3146 Bears

Coin: [[Bears-a488be16]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 138/130=1.06 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +193% (need +50..+300), 1h +193% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] PASS: liq $38,058 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 138/130=1.06 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.02 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 40.725%, max drawdown 0.0%, 30m change 40.725%, first touch TP, hypothetical exit TP 37.938% → WIN
