---
near_miss: "NM-0098"
symbol: "Coiner"
contract: "0x224c0020848616747a432131Cc2b0c7244A4a0e0"
detected_at: "2026-12-02T09:42:46-05:00"
failed_check: "F3"
failed_detail: "liq $25,261 (need >=$30,000; filter (c) >=$20,000 ok)"
margin_diff: -4739
margin_diff_pct: -15.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 158.921
max_drawdown_pct: -21.036
chg_30m_pct: 68.486
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -21.306
hypothetical_outcome: "LOSS"
smart_wallet_count: 14
tags: ["near-miss", "failed/F3", "loss"]
---
# Near miss NM-0098 Coiner

Coin: [[Coiner-224ca0e0]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $25,261 (need >=$30,000; filter (c) >=$20,000 ok)

## All checks
- [[Rule F1]] PASS: 5m +140% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 1.54 (need >=0.82)
- [[Rule F3]] FAIL: liq $25,261 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 68/31=2.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.92 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 158.921%, max drawdown -21.036%, 30m change 68.486%, first touch SL, hypothetical exit STOP -21.306% → LOSS
