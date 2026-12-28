---
near_miss: "NM-3600"
symbol: "Bcash"
contract: "0xB2000000000000000000009cD0ca9d9C19b1aA01"
detected_at: "2026-12-22T16:57:22-05:00"
failed_check: "F3"
failed_detail: "liq $15,480 (need >=$20,000; filter (c) >=$20,000 FAIL)"
margin_diff: -4520
margin_diff_pct: -22.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 72.574
max_drawdown_pct: -81.695
chg_30m_pct: -81.617
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.817
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F3", "win"]
---
# Near miss NM-3600 Bcash

Coin: [[Bcash-b200aa01]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $15,480 (need >=$20,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +128% (need +50..+300), 1h +301% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.66 (need >=0.82)
- [[Rule F3]] FAIL: liq $15,480 (need >=$20,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 189/82=2.30 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.27 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 72.574%, max drawdown -81.695%, 30m change -81.617%, first touch TP, hypothetical exit TP 21.817% → WIN
