---
near_miss: "NM-5333"
symbol: "Hedwig"
contract: "0x47C4490B34F4F98a5F4A952B77B02D913b9e7F29"
detected_at: "2026-12-26T23:15:25-05:00"
failed_check: "F1"
failed_detail: "5m +304% (need +50..+300), 1h +304% (need <= +3500)"
margin_diff: 4.0
margin_diff_pct: 1.33
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 36.023
max_drawdown_pct: -1.813
chg_30m_pct: 36.023
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 33.33
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-5333 Hedwig

Coin: [[Hedwig-47c47f29]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +304% (need +50..+300), 1h +304% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +304% (need +50..+300), 1h +304% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.99 (need >=0.82)
- [[Rule F3]] PASS: liq $20,667 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 66/27=2.44 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.88 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 36.023%, max drawdown -1.813%, 30m change 36.023%, first touch TP, hypothetical exit TP 33.33% → WIN
