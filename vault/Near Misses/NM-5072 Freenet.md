---
near_miss: "NM-5072"
symbol: "Freenet"
contract: "0xd876098a6dAB63a69C87187a315d8D4Bd71C1bB6"
detected_at: "2026-12-26T08:36:33-05:00"
failed_check: "F4"
failed_detail: "buys/sells 87/72=1.21 (need >=2)"
margin_diff: -0.792
margin_diff_pct: -39.6
f7_status: "PASS"
tracking_status: "tracking"
max_gain_pct: 40.137
max_drawdown_pct: 0.0
chg_30m_pct: null
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 37.362
hypothetical_outcome: null
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "tracking"]
---
# Near miss NM-5072 Freenet

Coin: [[Freenet-d8761bb6]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 87/72=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +121% (need +50..+300), 1h +121% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.32 (need >=0.82)
- [[Rule F3]] PASS: liq $35,290 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 87/72=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.74 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status tracking, max gain 40.137%, max drawdown 0.0%, 30m change None%, first touch TP, hypothetical exit TP 37.362% → tracking
