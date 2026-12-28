---
near_miss: "NM-4862"
symbol: "Pyon"
contract: "0x011C860358864F116d8795bC8F9DDc7713501f2e"
detected_at: "2026-12-25T21:03:30-05:00"
failed_check: "F4"
failed_detail: "buys/sells 67/53=1.26 (need >=2)"
margin_diff: -0.736
margin_diff_pct: -36.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 64.464
max_drawdown_pct: 0.0
chg_30m_pct: 64.464
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 57.968
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4862 Pyon

Coin: [[Pyon-011c1f2e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 67/53=1.26 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +169% (need +50..+300), 1h +169% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.00 (need >=0.82)
- [[Rule F3]] PASS: liq $39,173 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 67/53=1.26 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.53 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 64.464%, max drawdown 0.0%, 30m change 64.464%, first touch TP, hypothetical exit TP 57.968% → WIN
