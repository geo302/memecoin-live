---
near_miss: "NM-0782"
symbol: "ORIGAMI"
contract: "0xd152C23D192B17A3a0580ba4A219a09E37CC1218"
detected_at: "2026-12-15T10:04:17-05:00"
failed_check: "F4"
failed_detail: "buys/sells 82/72=1.14 (need >=2)"
margin_diff: -0.861
margin_diff_pct: -43.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 6.714
max_drawdown_pct: -5.307
chg_30m_pct: 6.714
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 4.6
hypothetical_outcome: "WIN"
smart_wallet_count: 15
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0782 ORIGAMI

Coin: [[ORIGAMI-d1521218]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 82/72=1.14 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +199% (need +50..+300), 1h +199% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $36,174 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 82/72=1.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.12 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 6.714%, max drawdown -5.307%, 30m change 6.714%, first touch neither, hypothetical exit F6_TIME 4.6% → WIN
