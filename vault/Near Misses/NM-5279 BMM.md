---
near_miss: "NM-5279"
symbol: "BMM"
contract: "0x635D9Dc87fE40c7630927083993ada1a96921b8b"
detected_at: "2026-12-26T19:52:07-05:00"
failed_check: "F3"
failed_detail: "liq $19,326 (need >=$20,000; filter (c) >=$20,000 FAIL)"
margin_diff: -674
margin_diff_pct: -3.37
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 42.407
max_drawdown_pct: 0.0
chg_30m_pct: 42.407
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.749
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F3", "win"]
---
# Near miss NM-5279 BMM

Coin: [[BMM-635d1b8b]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $19,326 (need >=$20,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +255% (need +50..+300), 1h +255% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] FAIL: liq $19,326 (need >=$20,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 57/20=2.85 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.54 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 42.407%, max drawdown 0.0%, 30m change 42.407%, first touch TP, hypothetical exit TP 21.749% → WIN
