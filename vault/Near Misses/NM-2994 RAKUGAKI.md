---
near_miss: "NM-2994"
symbol: "RAKUGAKI"
contract: "0x24a930d54b6ff3e42bc0d02a7c5ccd7Df44993bE"
detected_at: "2026-12-21T01:15:49-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/61=1.18 (need >=2)"
margin_diff: -0.82
margin_diff_pct: -41.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 30.432
max_drawdown_pct: 0.0
chg_30m_pct: 12.558
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 27.849
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2994 RAKUGAKI

Coin: [[RAKUGAKI-24a993be]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/61=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +165% (need +50..+300), 1h +165% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $36,993 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/61=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.25 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 30.432%, max drawdown 0.0%, 30m change 12.558%, first touch TP, hypothetical exit TP 27.849% → WIN
