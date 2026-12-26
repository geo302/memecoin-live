---
near_miss: "NM-4850"
symbol: "DRIP"
contract: "0x04bfad4CB0F260Bf30eDC19574D42de4de670E59"
detected_at: "2026-12-25T20:34:07-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.46 (need >=0.82)"
margin_diff: -0.363
margin_diff_pct: -44.27
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 273.63
max_drawdown_pct: 0.0
chg_30m_pct: 134.816
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 24.278
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-4850 DRIP

Coin: [[DRIP-04bf0e59]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.46 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +178% (need +50..+300), 1h +178% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.46 (need >=0.82)
- [[Rule F3]] PASS: liq $26,055 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 27/6=4.50 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 18.46 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 273.63%, max drawdown 0.0%, 30m change 134.816%, first touch TP, hypothetical exit TP 24.278% → WIN
