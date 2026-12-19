---
near_miss: "NM-0496"
symbol: "FRONTIER"
contract: "0x6B2D4cA6438bEDCcF425bde6D2FBe7D9d51878cd"
detected_at: "2026-12-12T15:11:34-05:00"
failed_check: "F1"
failed_detail: "5m +417% (need +50..+300), 1h +417% (need <= +3500)"
margin_diff: 117.0
margin_diff_pct: 39.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 21.832
max_drawdown_pct: -3.497
chg_30m_pct: 6.931
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.42
hypothetical_outcome: "WIN"
smart_wallet_count: 25
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0496 FRONTIER

Coin: [[FRONTIER-6b2d78cd]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +417% (need +50..+300), 1h +417% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +417% (need +50..+300), 1h +417% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.02 (need >=0.82)
- [[Rule F3]] PASS: liq $21,622 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 61/28=2.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.38 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 21.832%, max drawdown -3.497%, 30m change 6.931%, first touch TP, hypothetical exit TP 19.42% → WIN
