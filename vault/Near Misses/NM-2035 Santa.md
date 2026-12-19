---
near_miss: "NM-2035"
symbol: "Santa"
contract: "0x30EbFe2F35f8e51Bc3D30e263C15e3ad71312cA9"
detected_at: "2026-12-18T23:43:53-05:00"
failed_check: "F4"
failed_detail: "buys/sells 70/63=1.11 (need >=2)"
margin_diff: -0.889
margin_diff_pct: -44.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 23.836
max_drawdown_pct: 0.0
chg_30m_pct: 11.989
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.384
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2035 Santa

Coin: [[Santa-30eb2ca9]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 70/63=1.11 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +142% (need +50..+300), 1h +142% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $36,463 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 70/63=1.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.16 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 23.836%, max drawdown 0.0%, 30m change 11.989%, first touch TP, hypothetical exit TP 21.384% → WIN
