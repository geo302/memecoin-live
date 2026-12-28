---
near_miss: "NM-0345"
symbol: "KALOS"
contract: "0xE792555c82f3992D33311C6F81aC27d6F0B44384"
detected_at: "2026-12-09T14:25:34-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.52 (need >=0.82)"
margin_diff: -0.304
margin_diff_pct: -37.07
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 37.144
max_drawdown_pct: -23.225
chg_30m_pct: 35.886
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -15.239
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-0345 KALOS

Coin: [[KALOS-e7924384]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.52 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +83.28% (need +50..+300), 1h +355% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.52 (need >=0.82)
- [[Rule F3]] PASS: liq $25,583 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 219/33=6.64 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 19.52 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 37.144%, max drawdown -23.225%, 30m change 35.886%, first touch SL, hypothetical exit STOP -15.239% → LOSS
