---
near_miss: "NM-4241"
symbol: "TYPTO"
contract: "0x99F01e097964a81c0BD0a6aa1300BcbfFec6Cb84"
detected_at: "2026-12-24T07:40:02-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.59 (need >=0.82)"
margin_diff: -0.225
margin_diff_pct: -27.44
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 114.416
max_drawdown_pct: -3.264
chg_30m_pct: 90.554
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 52.435
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-4241 TYPTO

Coin: [[TYPTO-99f0cb84]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.59 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +269% (need +50..+300), 1h +269% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.59 (need >=0.82)
- [[Rule F3]] PASS: liq $31,163 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 37/15=2.47 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.53 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 114.416%, max drawdown -3.264%, 30m change 90.554%, first touch TP, hypothetical exit TP 52.435% → WIN
