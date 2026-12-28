---
near_miss: "NM-5121"
symbol: "DEXONUS"
contract: "0x95c9d6b0e584c76e04793553f671244b3b01e5f5"
detected_at: "2026-12-26T11:52:45-05:00"
failed_check: "F3"
failed_detail: "liq $17,385 (need >=$20,000; filter (c) >=$20,000 FAIL)"
margin_diff: -2615
margin_diff_pct: -13.08
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 55.995
max_drawdown_pct: -67.288
chg_30m_pct: 55.995
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -67.936
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F3", "loss"]
---
# Near miss NM-5121 DEXONUS

Coin: [[DEXONUS-95c9e5f5]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $17,385 (need >=$20,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +261.28% (need +50..+300), 1h +261.28% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] FAIL: liq $17,385 (need >=$20,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 44/15=2.93 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.69 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 55.995%, max drawdown -67.288%, 30m change 55.995%, first touch SL, hypothetical exit STOP -67.936% → LOSS
