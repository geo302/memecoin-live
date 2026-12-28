---
near_miss: "NM-4987"
symbol: "FlyTrader"
contract: "0x8d322DAFECBd5eE304B2647BE5eE7e6D6C186B8D"
detected_at: "2026-12-26T03:40:11-05:00"
failed_check: "F4"
failed_detail: "buys/sells 74/67=1.10 (need >=2)"
margin_diff: -0.896
margin_diff_pct: -44.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 59.824
max_drawdown_pct: -1.283
chg_30m_pct: 59.824
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 39.65
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4987 FlyTrader

Coin: [[FlyTrader-8d326b8d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 74/67=1.10 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +152% (need +50..+300), 1h +152% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.12 (need >=0.82)
- [[Rule F3]] PASS: liq $37,358 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 74/67=1.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.32 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 59.824%, max drawdown -1.283%, 30m change 59.824%, first touch TP, hypothetical exit TP 39.65% → WIN
