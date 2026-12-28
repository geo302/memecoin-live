---
near_miss: "NM-0636"
symbol: "LOCKIN"
contract: "0xB20000000000000000000069b503d00D8E8ac1ef"
detected_at: "2026-12-13T12:56:38-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.30 (need >=0.82)"
margin_diff: -0.517
margin_diff_pct: -63.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 156.512
max_drawdown_pct: 0.0
chg_30m_pct: 147.271
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.107
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0636 LOCKIN

Coin: [[LOCKIN-b200c1ef]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.30 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +135% (need +50..+300), 1h +135% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.30 (need >=0.82)
- [[Rule F3]] PASS: liq $30,933 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 25/6=4.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 17.64 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 156.512%, max drawdown 0.0%, 30m change 147.271%, first touch TP, hypothetical exit TP 22.107% → WIN
