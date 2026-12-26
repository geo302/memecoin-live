---
near_miss: "NM-4271"
symbol: "Fcc reward"
contract: "0xb2000000000000000000003262e39eDe2558cb82"
detected_at: "2026-12-24T09:08:26-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.67 (need >=0.82)"
margin_diff: -0.147
margin_diff_pct: -17.93
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 182.514
max_drawdown_pct: 0.0
chg_30m_pct: 150.799
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 28.655
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-4271 Fccreward

Coin: [[Fccreward-b200cb82]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.67 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +214% (need +50..+300), 1h +246% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.67 (need >=0.82)
- [[Rule F3]] PASS: liq $25,789 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 45/19=2.37 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.41 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 182.514%, max drawdown 0.0%, 30m change 150.799%, first touch TP, hypothetical exit TP 28.655% → WIN
