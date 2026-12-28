---
near_miss: "NM-5107"
symbol: "Happyfeet"
contract: "0x6fcB1570b40C687dc504d1d2607369a54ca66C2c"
detected_at: "2026-12-26T10:56:55-05:00"
failed_check: "F4"
failed_detail: "buys/sells 86/47=1.83 (need >=2)"
margin_diff: -0.17
margin_diff_pct: -8.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 45.249
max_drawdown_pct: 0.0
chg_30m_pct: 45.249
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 42.372
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-5107 Happyfeet

Coin: [[Happyfeet-6fcb6c2c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 86/47=1.83 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +169% (need +50..+300), 1h +169% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $38,805 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 86/47=1.83 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.6 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 45.249%, max drawdown 0.0%, 30m change 45.249%, first touch TP, hypothetical exit TP 42.372% → WIN
