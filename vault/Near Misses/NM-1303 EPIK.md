---
near_miss: "NM-1303"
symbol: "EPIK"
contract: "0xE99Ba3edC84a2B1D6156f33a88EB4909Df3d0874"
detected_at: "2026-12-17T03:46:35-05:00"
failed_check: "F4"
failed_detail: "buys/sells 85/76=1.12 (need >=2)"
margin_diff: -0.882
margin_diff_pct: -44.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 11.654
max_drawdown_pct: 0.0
chg_30m_pct: 7.816
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 5.681
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1303 EPIK

Coin: [[EPIK-e99b0874]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 85/76=1.12 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +171% (need +50..+300), 1h +171% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.06 (need >=0.82)
- [[Rule F3]] PASS: liq $34,869 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 85/76=1.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.3 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 11.654%, max drawdown 0.0%, 30m change 7.816%, first touch neither, hypothetical exit TIME_30M 5.681% → WIN
