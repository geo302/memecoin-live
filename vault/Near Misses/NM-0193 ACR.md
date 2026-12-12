---
near_miss: "NM-0193"
symbol: "ACR"
contract: "0xa8EA335381A622c866d1f0ffc6a3a099eCbB2000"
detected_at: "2026-12-07T09:22:25-05:00"
failed_check: "F4"
failed_detail: "buys/sells 295/158=1.87 (need >=2)"
margin_diff: -0.133
margin_diff_pct: -6.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 36.903
max_drawdown_pct: -28.446
chg_30m_pct: 10.599
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -29.863
hypothetical_outcome: "LOSS"
smart_wallet_count: 80
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0193 ACR

Coin: [[ACR-a8ea2000]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 295/158=1.87 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +58.47% (need +50..+300), 1h +3470% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.97 (need >=0.82)
- [[Rule F3]] PASS: liq $55,844 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 295/158=1.87 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.7 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 36.903%, max drawdown -28.446%, 30m change 10.599%, first touch SL, hypothetical exit STOP -29.863% → LOSS
