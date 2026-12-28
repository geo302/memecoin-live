---
near_miss: "NM-5313"
symbol: "5chan"
contract: "0xf2Cfb79392b6f0dbC4E5655B7CA2231A40e088f2"
detected_at: "2026-12-26T22:02:43-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.57 (need >=0.82)"
margin_diff: -0.246
margin_diff_pct: -30.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 54.281
max_drawdown_pct: 0.0
chg_30m_pct: 54.281
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 47.607
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5313 5chan

Coin: [[5chan-f2cf88f2]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.57 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +115% (need +50..+300), 1h +115% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.57 (need >=0.82)
- [[Rule F3]] PASS: liq $34,733 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 66/25=2.64 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.85 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 54.281%, max drawdown 0.0%, 30m change 54.281%, first touch TP, hypothetical exit TP 47.607% → WIN
