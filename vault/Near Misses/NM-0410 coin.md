---
near_miss: "NM-0410"
symbol: "パンチ"
contract: "0x8793479fCf2161Ce5b4a3Dc253A36A1F919d82f6"
detected_at: "2026-12-11T04:11:05-05:00"
failed_check: "F1"
failed_detail: "5m +10.54% (need +50..+300), 1h +845% (need <= +3500)"
margin_diff: -39.46
margin_diff_pct: -78.92
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 7.743
max_drawdown_pct: -26.077
chg_30m_pct: -20.964
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -13.15
hypothetical_outcome: "LOSS"
smart_wallet_count: 12
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0410 coin

Coin: [[coin-879382f6]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +10.54% (need +50..+300), 1h +845% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +10.54% (need +50..+300), 1h +845% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.47 (need >=0.82)
- [[Rule F3]] PASS: liq $74,655 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 179/78=2.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.7 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 7.743%, max drawdown -26.077%, 30m change -20.964%, first touch SL, hypothetical exit STOP -13.15% → LOSS
