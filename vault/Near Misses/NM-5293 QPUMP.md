---
near_miss: "NM-5293"
symbol: "QPUMP"
contract: "0x7744dFbA540120759A8023c5576D9bd1450d6cD2"
detected_at: "2026-12-26T20:58:39-05:00"
failed_check: "F3"
failed_detail: "liq $17,095 (need >=$20,000; filter (c) >=$20,000 FAIL)"
margin_diff: -2905
margin_diff_pct: -14.52
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 75.281
max_drawdown_pct: 0.0
chg_30m_pct: 75.281
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 27.044
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F3", "win"]
---
# Near miss NM-5293 QPUMP

Coin: [[QPUMP-77446cd2]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $17,095 (need >=$20,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +177% (need +50..+300), 1h +177% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.05 (need >=0.82)
- [[Rule F3]] FAIL: liq $17,095 (need >=$20,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 61/24=2.54 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.14 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 75.281%, max drawdown 0.0%, 30m change 75.281%, first touch TP, hypothetical exit TP 27.044% → WIN
