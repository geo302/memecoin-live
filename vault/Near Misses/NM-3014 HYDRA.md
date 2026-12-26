---
near_miss: "NM-3014"
symbol: "HYDRA"
contract: "0xe522145Afcf6C8ca0FCb182cB31978a8afc0b0cC"
detected_at: "2026-12-21T02:36:54-05:00"
failed_check: "F3"
failed_detail: "liq $17,070 (need >=$20,000; filter (c) >=$20,000 FAIL)"
margin_diff: -2930
margin_diff_pct: -14.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 117.483
max_drawdown_pct: -69.951
chg_30m_pct: -69.951
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.236
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F3", "win"]
---
# Near miss NM-3014 HYDRA

Coin: [[HYDRA-e522b0cc]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $17,070 (need >=$20,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +75.61% (need +50..+300), 1h +3131% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 4.10 (need >=0.82)
- [[Rule F3]] FAIL: liq $17,070 (need >=$20,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 242/83=2.92 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.83 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 117.483%, max drawdown -69.951%, 30m change -69.951%, first touch TP, hypothetical exit TP 20.236% → WIN
