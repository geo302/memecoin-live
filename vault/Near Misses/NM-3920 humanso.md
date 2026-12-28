---
near_miss: "NM-3920"
symbol: "humanso"
contract: "0x7915326A03940DAEeb138A7C0CdeE9E764A09B23"
detected_at: "2026-12-23T12:57:27-05:00"
failed_check: "F4"
failed_detail: "buys/sells 78/61=1.28 (need >=2)"
margin_diff: -0.721
margin_diff_pct: -36.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 4.162
max_drawdown_pct: 0.0
chg_30m_pct: 4.162
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 2.099
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3920 humanso

Coin: [[humanso-79159b23]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 78/61=1.28 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +209% (need +50..+300), 1h +209% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $39,953 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 78/61=1.28 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.44 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 4.162%, max drawdown 0.0%, 30m change 4.162%, first touch neither, hypothetical exit F6_TIME 2.099% → WIN
