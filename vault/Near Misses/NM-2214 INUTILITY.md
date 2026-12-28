---
near_miss: "NM-2214"
symbol: "INUTILITY"
contract: "0x3dFF0aBdb1A02571725190c2B2c880234cdF201f"
detected_at: "2026-12-19T07:56:26-05:00"
failed_check: "F4"
failed_detail: "buys/sells 123/76=1.62 (need >=2)"
margin_diff: -0.382
margin_diff_pct: -19.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 12.789
max_drawdown_pct: 0.0
chg_30m_pct: 12.789
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 10.555
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2214 INUTILITY

Coin: [[INUTILITY-3dff201f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 123/76=1.62 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +141% (need +50..+300), 1h +873% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.94 (need >=0.82)
- [[Rule F3]] PASS: liq $31,786 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 123/76=1.62 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.17 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 12.789%, max drawdown 0.0%, 30m change 12.789%, first touch neither, hypothetical exit TIME_30M 10.555% → WIN
