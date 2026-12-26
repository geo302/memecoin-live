---
near_miss: "NM-3144"
symbol: "BASEDUCK"
contract: "0xb2000000000000000000001F55f88CFC0bcaa464"
detected_at: "2026-12-21T12:12:22-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.44 (need >=0.82)"
margin_diff: -0.376
margin_diff_pct: -45.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 143.81
max_drawdown_pct: 0.0
chg_30m_pct: 68.172
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 24.098
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-3144 BASEDUCK

Coin: [[BASEDUCK-b200a464]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.44 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +193% (need +50..+300), 1h +193% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.44 (need >=0.82)
- [[Rule F3]] PASS: liq $26,919 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 39/11=3.55 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 16.53 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 143.81%, max drawdown 0.0%, 30m change 68.172%, first touch TP, hypothetical exit TP 24.098% → WIN
