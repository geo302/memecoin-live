---
near_miss: "NM-3009"
symbol: "Timothée"
contract: "0x78f72019e9D96B11D2eC4dD73F16B35b0D7b93F8"
detected_at: "2026-12-21T02:13:58-05:00"
failed_check: "F4"
failed_detail: "buys/sells 96/84=1.14 (need >=2)"
margin_diff: -0.857
margin_diff_pct: -42.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 24.056
max_drawdown_pct: 0.0
chg_30m_pct: 24.056
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.599
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3009 Timothe

Coin: [[Timothe-78f793f8]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 96/84=1.14 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +215% (need +50..+300), 1h +215% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.12 (need >=0.82)
- [[Rule F3]] PASS: liq $40,535 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 96/84=1.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.41 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 24.056%, max drawdown 0.0%, 30m change 24.056%, first touch TP, hypothetical exit TP 21.599% → WIN
