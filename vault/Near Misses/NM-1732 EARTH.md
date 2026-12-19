---
near_miss: "NM-1732"
symbol: "EARTH"
contract: "0x4190C41C8b7d73316B2addc7D8814d15cc6D8cE9"
detected_at: "2026-12-18T07:46:06-05:00"
failed_check: "F4"
failed_detail: "buys/sells 92/89=1.03 (need >=2)"
margin_diff: -0.966
margin_diff_pct: -48.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 8.932
max_drawdown_pct: 0.0
chg_30m_pct: 8.932
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 6.775
hypothetical_outcome: "WIN"
smart_wallet_count: 19
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1732 EARTH

Coin: [[EARTH-41908ce9]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 92/89=1.03 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +155% (need +50..+300), 1h +155% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.20 (need >=0.82)
- [[Rule F3]] PASS: liq $34,513 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 92/89=1.03 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.26 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 8.932%, max drawdown 0.0%, 30m change 8.932%, first touch neither, hypothetical exit F6_TIME 6.775% → WIN
