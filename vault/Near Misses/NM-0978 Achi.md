---
near_miss: "NM-0978"
symbol: "Achi"
contract: "0x8a869657F119ea849A493BA9190b593cfeE4b0c3"
detected_at: "2026-12-16T02:00:13-05:00"
failed_check: "F4"
failed_detail: "buys/sells 80/72=1.11 (need >=2)"
margin_diff: -0.889
margin_diff_pct: -44.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 25.384
max_drawdown_pct: 0.0
chg_30m_pct: 25.384
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.901
hypothetical_outcome: "WIN"
smart_wallet_count: 17
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0978 Achi

Coin: [[Achi-8a86b0c3]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 80/72=1.11 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +174% (need +50..+300), 1h +174% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $34,665 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 80/72=1.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.11 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 25.384%, max drawdown 0.0%, 30m change 25.384%, first touch TP, hypothetical exit TP 22.901% → WIN
