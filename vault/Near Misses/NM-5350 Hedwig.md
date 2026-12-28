---
near_miss: "NM-5350"
symbol: "Hedwig"
contract: "0xC18284A20a0A3b4C3C56723C257DF94506fd19dD"
detected_at: "2026-12-26T23:56:29-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.50 (need >=0.82)"
margin_diff: -0.324
margin_diff_pct: -39.51
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 61.936
max_drawdown_pct: 0.0
chg_30m_pct: 61.936
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 58.73
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5350 Hedwig

Coin: [[Hedwig-c18219dd]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.50 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +128% (need +50..+300), 1h +128% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.50 (need >=0.82)
- [[Rule F3]] PASS: liq $35,824 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 56/25=2.24 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.98 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 61.936%, max drawdown 0.0%, 30m change 61.936%, first touch TP, hypothetical exit TP 58.73% → WIN
