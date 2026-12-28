---
near_miss: "NM-5371"
symbol: "TESTNET"
contract: "0xc75EE4a9f30Bfff727c23fd7eF5E5f93fc3B375B"
detected_at: "2026-12-27T01:23:47-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.59 (need >=0.82)"
margin_diff: -0.231
margin_diff_pct: -28.17
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 41.406
max_drawdown_pct: 0.0
chg_30m_pct: 41.406
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 38.147
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5371 TESTNET

Coin: [[TESTNET-c75e375b]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.59 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +116% (need +50..+300), 1h +116% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.59 (need >=0.82)
- [[Rule F3]] PASS: liq $34,846 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 65/24=2.71 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.01 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 41.406%, max drawdown 0.0%, 30m change 41.406%, first touch TP, hypothetical exit TP 38.147% → WIN
