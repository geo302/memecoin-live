---
near_miss: "NM-4201"
symbol: "PAIR"
contract: "0x4dF1977aF36f6df27C7af11F370869Abd7fe7d43"
detected_at: "2026-12-24T05:23:47-05:00"
failed_check: "F4"
failed_detail: "buys/sells 64/61=1.05 (need >=2)"
margin_diff: -0.951
margin_diff_pct: -47.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 41.768
max_drawdown_pct: 0.0
chg_30m_pct: 41.768
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.249
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4201 PAIR

Coin: [[PAIR-4df17d43]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 64/61=1.05 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +165% (need +50..+300), 1h +165% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] PASS: liq $38,379 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 64/61=1.05 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.08 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 41.768%, max drawdown 0.0%, 30m change 41.768%, first touch TP, hypothetical exit TP 20.249% → WIN
