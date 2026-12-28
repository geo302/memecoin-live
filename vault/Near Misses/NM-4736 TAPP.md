---
near_miss: "NM-4736"
symbol: "TAPP"
contract: "0x228174611dB573fA81a4DC559921EC0d3DD49AF7"
detected_at: "2026-12-25T14:02:58-05:00"
failed_check: "F4"
failed_detail: "buys/sells 58/44=1.32 (need >=2)"
margin_diff: -0.682
margin_diff_pct: -34.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 64.583
max_drawdown_pct: 0.0
chg_30m_pct: 62.5
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 61.324
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4736 TAPP

Coin: [[TAPP-22819af7]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 58/44=1.32 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +159% (need +50..+300), 1h +159% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $38,165 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 58/44=1.32 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.49 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 64.583%, max drawdown 0.0%, 30m change 62.5%, first touch TP, hypothetical exit TP 61.324% → WIN
