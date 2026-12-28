---
near_miss: "NM-5368"
symbol: "TESTNET"
contract: "0x8608b9DfEFcA402AB72Fc632749101C22E39ce29"
detected_at: "2026-12-27T01:21:19-05:00"
failed_check: "F4"
failed_detail: "buys/sells 94/57=1.65 (need >=2)"
margin_diff: -0.351
margin_diff_pct: -17.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 40.096
max_drawdown_pct: 0.0
chg_30m_pct: 40.096
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 37.321
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-5368 TESTNET

Coin: [[TESTNET-8608ce29]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 94/57=1.65 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +147% (need +50..+300), 1h +147% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.04 (need >=0.82)
- [[Rule F3]] PASS: liq $37,274 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 94/57=1.65 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.34 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 40.096%, max drawdown 0.0%, 30m change 40.096%, first touch TP, hypothetical exit TP 37.321% → WIN
