---
near_miss: "NM-1797"
symbol: "BingBing"
contract: "0x6A0519cE938e9045cB287C0fd3ab466F71Bac44A"
detected_at: "2026-12-18T11:36:57-05:00"
failed_check: "F4"
failed_detail: "buys/sells 67/64=1.05 (need >=2)"
margin_diff: -0.953
margin_diff_pct: -47.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 42.686
max_drawdown_pct: 0.0
chg_30m_pct: 42.686
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 39.86
hypothetical_outcome: "WIN"
smart_wallet_count: 15
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1797 BingBing

Coin: [[BingBing-6a05c44a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 67/64=1.05 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +123% (need +50..+300), 1h +123% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $33,541 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 67/64=1.05 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.03 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 42.686%, max drawdown 0.0%, 30m change 42.686%, first touch TP, hypothetical exit TP 39.86% → WIN
