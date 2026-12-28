---
near_miss: "NM-1402"
symbol: "CLANK"
contract: "0x8f43fe9C531E6738b60C5924Cb321De51a9AA8Ce"
detected_at: "2026-12-17T09:26:29-05:00"
failed_check: "F4"
failed_detail: "buys/sells 67/43=1.56 (need >=2)"
margin_diff: -0.442
margin_diff_pct: -22.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 91.57
max_drawdown_pct: 0.0
chg_30m_pct: 45.558
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 24.393
hypothetical_outcome: "WIN"
smart_wallet_count: 40
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1402 CLANK

Coin: [[CLANK-8f43a8ce]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 67/43=1.56 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +80.43% (need +50..+300), 1h +447% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.12 (need >=0.82)
- [[Rule F3]] PASS: liq $26,591 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 67/43=1.56 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.24 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 91.57%, max drawdown 0.0%, 30m change 45.558%, first touch TP, hypothetical exit TP 24.393% → WIN
