---
near_miss: "NM-3985"
symbol: "SOLANA"
contract: "0x486d014AD2448E7BC92895744FBE7c21B4C7eca7"
detected_at: "2026-12-23T17:13:33-05:00"
failed_check: "F4"
failed_detail: "buys/sells 56/48=1.17 (need >=2)"
margin_diff: -0.833
margin_diff_pct: -41.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 64.838
max_drawdown_pct: 0.0
chg_30m_pct: 64.838
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 32.043
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3985 SOLANA

Coin: [[SOLANA-486deca7]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 56/48=1.17 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +131% (need +50..+300), 1h +131% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $35,056 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 56/48=1.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.17 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 64.838%, max drawdown 0.0%, 30m change 64.838%, first touch TP, hypothetical exit TP 32.043% → WIN
