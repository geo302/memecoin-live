---
near_miss: "NM-5169"
symbol: "UBERDRIVER"
contract: "0xDFF5649654bE6843305807b0eC8222fCED88ea9C"
detected_at: "2026-12-26T14:16:35-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.42 (need >=0.82)"
margin_diff: -0.403
margin_diff_pct: -49.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 42.26
max_drawdown_pct: 0.0
chg_30m_pct: 42.26
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 32.058
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5169 UBERDRIVER

Coin: [[UBERDRIVER-dff5ea9c]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.42 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +146% (need +50..+300), 1h +146% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.42 (need >=0.82)
- [[Rule F3]] PASS: liq $37,251 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 54/22=2.45 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.33 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 42.26%, max drawdown 0.0%, 30m change 42.26%, first touch TP, hypothetical exit TP 32.058% → WIN
