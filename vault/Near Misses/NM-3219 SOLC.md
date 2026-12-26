---
near_miss: "NM-3219"
symbol: "SOLC"
contract: "0xafA40093c0D1a8653451300f0169fbf463e44676"
detected_at: "2026-12-21T16:52:25-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/61=1.33 (need >=2)"
margin_diff: -0.672
margin_diff_pct: -33.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 28.803
max_drawdown_pct: 0.0
chg_30m_pct: 28.803
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 26.252
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3219 SOLC

Coin: [[SOLC-afa44676]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/61=1.33 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +173% (need +50..+300), 1h +173% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.11 (need >=0.82)
- [[Rule F3]] PASS: liq $37,747 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/61=1.33 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.76 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 28.803%, max drawdown 0.0%, 30m change 28.803%, first touch TP, hypothetical exit TP 26.252% → WIN
