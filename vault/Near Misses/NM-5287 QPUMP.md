---
near_miss: "NM-5287"
symbol: "QPUMP"
contract: "0xbFD0ABCb18b70a268B6e1c79A88fC2BeB0752aa4"
detected_at: "2026-12-26T20:25:07-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.49 (need >=0.82)"
margin_diff: -0.328
margin_diff_pct: -40.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 60.697
max_drawdown_pct: 0.0
chg_30m_pct: 60.697
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 26.536
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5287 QPUMP

Coin: [[QPUMP-bfd02aa4]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.49 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +108% (need +50..+300), 1h +108% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.49 (need >=0.82)
- [[Rule F3]] PASS: liq $34,245 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 56/27=2.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.64 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 60.697%, max drawdown 0.0%, 30m change 60.697%, first touch TP, hypothetical exit TP 26.536% → WIN
