---
near_miss: "NM-2442"
symbol: "NRT"
contract: "0x9CEF807c9F4fb40059f7c48363E16c328BdB7536"
detected_at: "2026-12-19T19:24:33-05:00"
failed_check: "F1"
failed_detail: "5m +18.83% (need +50..+300), 1h +131% (need <= +3500)"
margin_diff: -31.17
margin_diff_pct: -62.34
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 14.709
max_drawdown_pct: -1.937
chg_30m_pct: 2.058
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -2.87
hypothetical_outcome: "LOSS"
smart_wallet_count: 79
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-2442 NRT

Coin: [[NRT-9cef7536]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +18.83% (need +50..+300), 1h +131% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +18.83% (need +50..+300), 1h +131% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.75 (need >=0.82)
- [[Rule F3]] PASS: liq $74,050 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 192/96=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.46 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 14.709%, max drawdown -1.937%, 30m change 2.058%, first touch neither, hypothetical exit F6_TIME -2.87% → LOSS
