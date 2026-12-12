---
near_miss: "NM-0140"
symbol: "HOPE"
contract: "0xB200000000000000000000442B10E89EDCBb3B7b"
detected_at: "2026-12-05T03:09:41-05:00"
failed_check: "F4"
failed_detail: "buys/sells 595/462=1.29 (need >=2)"
margin_diff: -0.712
margin_diff_pct: -35.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 33.361
max_drawdown_pct: -6.65
chg_30m_pct: 14.96
tp_before_sl: true
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -8.166
hypothetical_outcome: "LOSS"
smart_wallet_count: 59
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0140 HOPE

Coin: [[HOPE-b2003b7b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 595/462=1.29 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +72.3% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 2.82 (need >=0.82)
- [[Rule F3]] PASS: liq $38,430 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 595/462=1.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.4 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 33.361%, max drawdown -6.65%, 30m change 14.96%, first touch TP, hypothetical exit BREAKEVEN -8.166% → LOSS
