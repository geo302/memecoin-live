---
near_miss: "NM-5278"
symbol: "BMM"
contract: "0x0f4407909a2748ED3f693A46edd01c352fc6376c"
detected_at: "2026-12-26T19:48:50-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.46 (need >=0.82)"
margin_diff: -0.363
margin_diff_pct: -44.27
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 58.819
max_drawdown_pct: 0.0
chg_30m_pct: 58.819
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 25.87
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5278 BMM

Coin: [[BMM-0f44376c]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.46 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +128% (need +50..+300), 1h +128% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.46 (need >=0.82)
- [[Rule F3]] PASS: liq $35,915 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 59/24=2.46 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.37 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 58.819%, max drawdown 0.0%, 30m change 58.819%, first touch TP, hypothetical exit TP 25.87% → WIN
