---
near_miss: "NM-4667"
symbol: "humanso"
contract: "0x6049dA80f205e3378Eb05d90fCd180422F3BbE98"
detected_at: "2026-12-25T08:40:55-05:00"
failed_check: "F4"
failed_detail: "buys/sells 76/55=1.38 (need >=2)"
margin_diff: -0.618
margin_diff_pct: -30.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 62.651
max_drawdown_pct: 0.0
chg_30m_pct: 62.651
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 59.431
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4667 humanso

Coin: [[humanso-6049be98]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 76/55=1.38 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +149% (need +50..+300), 1h +149% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.05 (need >=0.82)
- [[Rule F3]] PASS: liq $38,875 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 76/55=1.38 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.81 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 62.651%, max drawdown 0.0%, 30m change 62.651%, first touch TP, hypothetical exit TP 59.431% → WIN
