---
near_miss: "NM-3713"
symbol: "SOLG"
contract: "0xb47CD016860F1C620c1a66CF44Ac9FcFec10Df36"
detected_at: "2026-12-22T23:41:33-05:00"
failed_check: "F4"
failed_detail: "buys/sells 66/51=1.29 (need >=2)"
margin_diff: -0.706
margin_diff_pct: -35.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 28.685
max_drawdown_pct: 0.0
chg_30m_pct: 28.685
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 24.184
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3713 SOLG

Coin: [[SOLG-b47cdf36]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 66/51=1.29 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +163% (need +50..+300), 1h +163% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $37,174 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 66/51=1.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.46 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 28.685%, max drawdown 0.0%, 30m change 28.685%, first touch TP, hypothetical exit TP 24.184% → WIN
