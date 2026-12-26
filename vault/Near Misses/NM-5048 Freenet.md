---
near_miss: "NM-5048"
symbol: "Freenet"
contract: "0xf4402BF825DFCe09f51C6876634CCAdd5B7Fcd52"
detected_at: "2026-12-26T07:03:11-05:00"
failed_check: "F4"
failed_detail: "buys/sells 64/44=1.45 (need >=2)"
margin_diff: -0.545
margin_diff_pct: -27.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 36.995
max_drawdown_pct: 0.0
chg_30m_pct: 36.995
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 32.886
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-5048 Freenet

Coin: [[Freenet-f440cd52]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 64/44=1.45 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +185% (need +50..+300), 1h +185% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $39,914 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 64/44=1.45 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.75 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 36.995%, max drawdown 0.0%, 30m change 36.995%, first touch TP, hypothetical exit TP 32.886% → WIN
