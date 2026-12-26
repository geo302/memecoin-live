---
near_miss: "NM-4280"
symbol: "trenchmas"
contract: "0xc1CC3Bc892586b19f6c2DF929C77E89c39AB6E1d"
detected_at: "2026-12-24T09:50:23-05:00"
failed_check: "F4"
failed_detail: "buys/sells 85/66=1.29 (need >=2)"
margin_diff: -0.712
margin_diff_pct: -35.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 27.71
max_drawdown_pct: 0.0
chg_30m_pct: 18.558
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 25.181
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4280 trenchmas

Coin: [[trenchmas-c1cc6e1d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 85/66=1.29 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +232% (need +50..+300), 1h +232% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] PASS: liq $42,965 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 85/66=1.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.55 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 27.71%, max drawdown 0.0%, 30m change 18.558%, first touch TP, hypothetical exit TP 25.181% → WIN
