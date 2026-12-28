---
near_miss: "NM-2011"
symbol: "CAT"
contract: "0xdF0CcF7b7c9e2F3041dE1b226172FbBFc8966df3"
detected_at: "2026-12-18T22:24:16-05:00"
failed_check: "F4"
failed_detail: "buys/sells 84/72=1.17 (need >=2)"
margin_diff: -0.833
margin_diff_pct: -41.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 30.088
max_drawdown_pct: 0.0
chg_30m_pct: 30.088
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 27.512
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2011 CAT

Coin: [[CAT-df0c6df3]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 84/72=1.17 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +151% (need +50..+300), 1h +151% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.99 (need >=0.82)
- [[Rule F3]] PASS: liq $37,072 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 84/72=1.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.32 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 30.088%, max drawdown 0.0%, 30m change 30.088%, first touch TP, hypothetical exit TP 27.512% → WIN
