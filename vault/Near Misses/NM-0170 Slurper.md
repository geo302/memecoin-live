---
near_miss: "NM-0170"
symbol: "Slurper"
contract: "0x35E2Eb514C8DF5E8eD21f3Ee991026F62F7B0777"
detected_at: "2026-12-06T05:45:04-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.66 (need >=0.82)"
margin_diff: -0.16
margin_diff_pct: -19.51
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -0.555
chg_30m_pct: -0.555
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -2.524
hypothetical_outcome: "LOSS"
smart_wallet_count: 55
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-0170 Slurper

Coin: [[Slurper-35e20777]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.66 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +62.08% (need +50..+300)
- [[Rule F2]] FAIL: vol1h/liq 0.66 (need >=0.82)
- [[Rule F3]] PASS: liq $20,270 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 101/46=2.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.05 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -0.555%, 30m change -0.555%, first touch neither, hypothetical exit F6_TIME -2.524% → LOSS
