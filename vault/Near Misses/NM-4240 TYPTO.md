---
near_miss: "NM-4240"
symbol: "TYPTO"
contract: "0x7c3Ee13b07A7c38Cf5FB0Bec2bd26390881A9B07"
detected_at: "2026-12-24T07:34:59-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.37 (need >=0.82)"
margin_diff: -0.452
margin_diff_pct: -55.12
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 186.52
max_drawdown_pct: 0.0
chg_30m_pct: 171.256
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 28.538
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-4240 TYPTO

Coin: [[TYPTO-7c3e9b07]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.37 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +77.55% (need +50..+300), 1h +100% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.37 (need >=0.82)
- [[Rule F3]] PASS: liq $28,676 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 64/28=2.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.94 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 186.52%, max drawdown 0.0%, 30m change 171.256%, first touch TP, hypothetical exit TP 28.538% → WIN
