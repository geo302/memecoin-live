---
near_miss: "NM-5216"
symbol: "TRUMP"
contract: "0x09348B04424C6E2ca24E6e21b165D37aa8EfAF30"
detected_at: "2026-12-26T16:00:19-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.43 (need >=0.82)"
margin_diff: -0.395
margin_diff_pct: -48.17
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 78.519
max_drawdown_pct: 0.0
chg_30m_pct: 67.375
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 35.604
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5216 TRUMP

Coin: [[TRUMP-0934af30]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.43 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +130% (need +50..+300), 1h +130% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.43 (need >=0.82)
- [[Rule F3]] PASS: liq $36,000 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 55/24=2.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.01 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 78.519%, max drawdown 0.0%, 30m change 67.375%, first touch TP, hypothetical exit TP 35.604% → WIN
