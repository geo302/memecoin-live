---
near_miss: "NM-4766"
symbol: "STAFFA"
contract: "0xA6eC14A4EAfe47326399CbF7A63185b697849189"
detected_at: "2026-12-25T15:50:13-05:00"
failed_check: "F4"
failed_detail: "buys/sells 94/59=1.59 (need >=2)"
margin_diff: -0.407
margin_diff_pct: -20.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 227.695
max_drawdown_pct: -2.863
chg_30m_pct: 227.695
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.214
hypothetical_outcome: "WIN"
smart_wallet_count: 48
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4766 STAFFA

Coin: [[STAFFA-a6ec9189]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 94/59=1.59 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +97.01% (need +50..+300), 1h +144% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.82 (need >=0.82)
- [[Rule F3]] PASS: liq $40,154 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 94/59=1.59 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.01 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 227.695%, max drawdown -2.863%, 30m change 227.695%, first touch TP, hypothetical exit TP 19.214% → WIN
