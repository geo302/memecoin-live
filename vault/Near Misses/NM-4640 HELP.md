---
near_miss: "NM-4640"
symbol: "HELP"
contract: "0x998e6070A0dD6107aC06ADced3235D204dFd1252"
detected_at: "2026-12-25T07:08:59-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.38 (need >=0.82)"
margin_diff: -0.436
margin_diff_pct: -53.17
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 41.489
max_drawdown_pct: 0.0
chg_30m_pct: 41.489
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 24.971
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-4640 HELP

Coin: [[HELP-998e1252]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.38 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +102% (need +50..+300), 1h +102% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.38 (need >=0.82)
- [[Rule F3]] PASS: liq $34,434 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 32/16=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.38 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 41.489%, max drawdown 0.0%, 30m change 41.489%, first touch TP, hypothetical exit TP 24.971% → WIN
