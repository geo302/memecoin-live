---
near_miss: "NM-0155"
symbol: "QRL"
contract: "0x2F113467E36e2ba6Ca543636B0b03BD2cc16776c"
detected_at: "2026-12-05T16:06:27-05:00"
failed_check: "F4"
failed_detail: "buys/sells 92/65=1.42 (need >=2)"
margin_diff: -0.585
margin_diff_pct: -29.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 45.355
max_drawdown_pct: -39.899
chg_30m_pct: -37.576
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -11.915
hypothetical_outcome: "LOSS"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0155 QRL

Coin: [[QRL-2f11776c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 92/65=1.42 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +84.18% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 1.06 (need >=0.82)
- [[Rule F3]] PASS: liq $42,303 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 92/65=1.42 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.89 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, top10 23.1%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 45.355%, max drawdown -39.899%, 30m change -37.576%, first touch SL, hypothetical exit STOP -11.915% → LOSS
