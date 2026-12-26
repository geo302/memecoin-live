---
near_miss: "NM-1974"
symbol: "Clavicular"
contract: "0x98A326f06fc9c863F0A7CCf801a3E53a943f3954"
detected_at: "2026-12-18T20:27:15-05:00"
failed_check: "F4"
failed_detail: "buys/sells 64/58=1.10 (need >=2)"
margin_diff: -0.897
margin_diff_pct: -44.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 19.899
max_drawdown_pct: 0.0
chg_30m_pct: 19.899
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 17.525
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1974 Clavicular

Coin: [[Clavicular-98a33954]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 64/58=1.10 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +172% (need +50..+300), 1h +172% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $38,382 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 64/58=1.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.04 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 19.899%, max drawdown 0.0%, 30m change 19.899%, first touch neither, hypothetical exit TIME_30M 17.525% → WIN
