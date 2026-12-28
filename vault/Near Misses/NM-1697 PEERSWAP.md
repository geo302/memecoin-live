---
near_miss: "NM-1697"
symbol: "PEERSWAP"
contract: "0x79B82D2f77c91D620b5B12157a150d9d712A3aBE"
detected_at: "2026-12-18T05:21:49-05:00"
failed_check: "F4"
failed_detail: "buys/sells 71/66=1.08 (need >=2)"
margin_diff: -0.924
margin_diff_pct: -46.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 43.807
max_drawdown_pct: 0.0
chg_30m_pct: 43.807
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 40.96
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1697 PEERSWAP

Coin: [[PEERSWAP-79b83abe]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 71/66=1.08 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +144% (need +50..+300), 1h +144% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.00 (need >=0.82)
- [[Rule F3]] PASS: liq $33,499 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 71/66=1.08 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.15 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 43.807%, max drawdown 0.0%, 30m change 43.807%, first touch TP, hypothetical exit TP 40.96% → WIN
