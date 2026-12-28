---
near_miss: "NM-4693"
symbol: "Fuku"
contract: "0x7814feffD2AB71c45F118faaBBFA7B6519E2d2C5"
detected_at: "2026-12-25T10:19:31-05:00"
failed_check: "F4"
failed_detail: "buys/sells 57/44=1.30 (need >=2)"
margin_diff: -0.705
margin_diff_pct: -35.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 67.797
max_drawdown_pct: 0.0
chg_30m_pct: 53.831
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 64.474
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4693 Fuku

Coin: [[Fuku-7814d2c5]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 57/44=1.30 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +150% (need +50..+300), 1h +150% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $37,293 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 57/44=1.30 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.44 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 67.797%, max drawdown 0.0%, 30m change 53.831%, first touch TP, hypothetical exit TP 64.474% → WIN
