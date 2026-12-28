---
near_miss: "NM-4717"
symbol: "TAPP"
contract: "0x5fbD14dEFfD84fE07F04a72Bcd971448fb7906EA"
detected_at: "2026-12-25T11:53:44-05:00"
failed_check: "F4"
failed_detail: "buys/sells 66/61=1.08 (need >=2)"
margin_diff: -0.918
margin_diff_pct: -45.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 21.84
max_drawdown_pct: -4.892
chg_30m_pct: 21.84
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.428
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4717 TAPP

Coin: [[TAPP-5fbd06ea]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 66/61=1.08 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +190% (need +50..+300), 1h +190% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.96 (need >=0.82)
- [[Rule F3]] PASS: liq $40,351 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 66/61=1.08 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.13 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 21.84%, max drawdown -4.892%, 30m change 21.84%, first touch TP, hypothetical exit TP 19.428% → WIN
