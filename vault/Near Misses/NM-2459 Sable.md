---
near_miss: "NM-2459"
symbol: "Sable"
contract: "0xb200000000000000000000ABd712BF7c5B338A04"
detected_at: "2026-12-19T20:12:22-05:00"
failed_check: "F1"
failed_detail: "5m +22.31% (need +50..+300), 1h +339% (need <= +3500)"
margin_diff: -27.69
margin_diff_pct: -55.38
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 28.828
max_drawdown_pct: -1.158
chg_30m_pct: 2.547
tp_before_sl: true
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -3.087
hypothetical_outcome: "LOSS"
smart_wallet_count: 33
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-2459 Sable

Coin: [[Sable-b2008a04]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +22.31% (need +50..+300), 1h +339% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +22.31% (need +50..+300), 1h +339% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.86 (need >=0.82)
- [[Rule F3]] PASS: liq $25,016 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 600/299=2.01 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.87 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 28.828%, max drawdown -1.158%, 30m change 2.547%, first touch TP, hypothetical exit F6_TIME -3.087% → LOSS
