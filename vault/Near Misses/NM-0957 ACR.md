---
near_miss: "NM-0957"
symbol: "ACR"
contract: "0x68d1cD4436DeBE1f12cB6813aC0D80e0B6F365f7"
detected_at: "2026-12-16T00:28:25-05:00"
failed_check: "F4"
failed_detail: "buys/sells 142/85=1.67 (need >=2)"
margin_diff: -0.329
margin_diff_pct: -16.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 534.643
max_drawdown_pct: -14.39
chg_30m_pct: 312.768
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -16.085
hypothetical_outcome: "LOSS"
smart_wallet_count: 29
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0957 ACR

Coin: [[ACR-68d165f7]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 142/85=1.67 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +133% (need +50..+300), 1h +659% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.25 (need >=0.82)
- [[Rule F3]] PASS: liq $28,599 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 142/85=1.67 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.59 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 534.643%, max drawdown -14.39%, 30m change 312.768%, first touch SL, hypothetical exit STOP -16.085% → LOSS
