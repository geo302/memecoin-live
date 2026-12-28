---
near_miss: "NM-5060"
symbol: "DEX"
contract: "0xe0AC805855223cd4d2fDd13cB5985C163641bE22"
detected_at: "2026-12-26T07:55:17-05:00"
failed_check: "F4"
failed_detail: "buys/sells 60/45=1.33 (need >=2)"
margin_diff: -0.667
margin_diff_pct: -33.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 55.33
max_drawdown_pct: 0.0
chg_30m_pct: 49.239
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 52.254
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-5060 DEX

Coin: [[DEX-e0acbe22]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 60/45=1.33 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +167% (need +50..+300), 1h +167% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $38,620 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 60/45=1.33 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.51 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 55.33%, max drawdown 0.0%, 30m change 49.239%, first touch TP, hypothetical exit TP 52.254% → WIN
