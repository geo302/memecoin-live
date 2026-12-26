---
near_miss: "NM-1750"
symbol: "gitworth"
contract: "0x47DBe0EE7cd10119327412e886CfF08129699f1f"
detected_at: "2026-12-18T08:51:48-05:00"
failed_check: "F4"
failed_detail: "buys/sells 65/57=1.14 (need >=2)"
margin_diff: -0.86
margin_diff_pct: -43.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 21.769
max_drawdown_pct: 0.0
chg_30m_pct: 21.293
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.357
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1750 gitworth

Coin: [[gitworth-47db9f1f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 65/57=1.14 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +174% (need +50..+300), 1h +174% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.82 (need >=0.82)
- [[Rule F3]] PASS: liq $35,457 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 65/57=1.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.1 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 21.769%, max drawdown 0.0%, 30m change 21.293%, first touch TP, hypothetical exit TP 19.357% → WIN
