---
near_miss: "NM-3032"
symbol: "MIRIN"
contract: "0xf2dC3525d73d68000e79cD798dba049469273BcD"
detected_at: "2026-12-21T05:02:14-05:00"
failed_check: "F4"
failed_detail: "buys/sells 64/55=1.16 (need >=2)"
margin_diff: -0.836
margin_diff_pct: -41.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 28.268
max_drawdown_pct: 0.0
chg_30m_pct: 28.268
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 24.655
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3032 MIRIN

Coin: [[MIRIN-f2dc3bcd]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 64/55=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +160% (need +50..+300), 1h +160% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $36,273 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 64/55=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.26 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 28.268%, max drawdown 0.0%, 30m change 28.268%, first touch TP, hypothetical exit TP 24.655% → WIN
