---
near_miss: "NM-0157"
symbol: "QRL"
contract: "0x2F113467E36e2ba6Ca543636B0b03BD2cc16776c"
detected_at: "2026-12-05T17:45:47-05:00"
failed_check: "F4"
failed_detail: "buys/sells 113/92=1.23 (need >=2)"
margin_diff: -0.772
margin_diff_pct: -38.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.162
max_drawdown_pct: -31.514
chg_30m_pct: -29.045
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 2.924
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0157 QRL

Coin: [[QRL-2f11776c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 113/92=1.23 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +51.16% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] PASS: liq $48,975 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 113/92=1.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.42 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, top10 18.4%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 9.162%, max drawdown -31.514%, 30m change -29.045%, first touch SL, hypothetical exit F6_TIME 2.924% → WIN
