---
near_miss: "NM-5090"
symbol: "WOLF"
contract: "0x630a1834b14c756F8A9481F07E937f4B409cEc0c"
detected_at: "2026-12-26T09:59:52-05:00"
failed_check: "F3"
failed_detail: "liq $15,340 (need >=$20,000; filter (c) >=$20,000 FAIL)"
margin_diff: -4660
margin_diff_pct: -23.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 4.981
max_drawdown_pct: -100.0
chg_30m_pct: -100.0
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -100.0
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F3", "loss"]
---
# Near miss NM-5090 WOLF

Coin: [[WOLF-630aec0c]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $15,340 (need >=$20,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +53.14% (need +50..+300), 1h +2663% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 5.22 (need >=0.82)
- [[Rule F3]] FAIL: liq $15,340 (need >=$20,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 251/102=2.46 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.92 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 4.981%, max drawdown -100.0%, 30m change -100.0%, first touch SL, hypothetical exit STOP -100.0% → LOSS
