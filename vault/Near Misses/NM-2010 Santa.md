---
near_miss: "NM-2010"
symbol: "Santa"
contract: "0x07d6dDAeF20edAfAF66f9E60CE6deA76Fff6415f"
detected_at: "2026-12-18T22:20:34-05:00"
failed_check: "F4"
failed_detail: "buys/sells 84/80=1.05 (need >=2)"
margin_diff: -0.95
margin_diff_pct: -47.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 27.188
max_drawdown_pct: 0.0
chg_30m_pct: 18.622
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 24.67
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2010 Santa

Coin: [[Santa-07d6415f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 84/80=1.05 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +175% (need +50..+300), 1h +175% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.09 (need >=0.82)
- [[Rule F3]] PASS: liq $38,897 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 84/80=1.05 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.19 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 27.188%, max drawdown 0.0%, 30m change 18.622%, first touch TP, hypothetical exit TP 24.67% → WIN
