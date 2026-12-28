---
near_miss: "NM-0186"
symbol: "USFF"
contract: "0xB200000000000000000000196FA82dEF9f18F8e3"
detected_at: "2026-12-06T19:52:04-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.44 (need >=0.82)"
margin_diff: -0.376
margin_diff_pct: -45.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 102.295
max_drawdown_pct: 0.0
chg_30m_pct: 88.076
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 90.042
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0186 USFF

Coin: [[USFF-b200f8e3]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.44 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +189% (need +50..+300), 1h +189% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.44 (need >=0.82)
- [[Rule F3]] PASS: liq $36,196 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 31/6=5.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 19.44 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 102.295%, max drawdown 0.0%, 30m change 88.076%, first touch TP, hypothetical exit TP 90.042% → WIN
