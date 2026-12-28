---
near_miss: "NM-3826"
symbol: "Life"
contract: "0xC1b4a3A121B09d88B70ef2BbCbCdE2A401dd52F0"
detected_at: "2026-12-23T06:56:11-05:00"
failed_check: "F4"
failed_detail: "buys/sells 69/46=1.50 (need >=2)"
margin_diff: -0.5
margin_diff_pct: -25.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 20.137
max_drawdown_pct: 0.0
chg_30m_pct: 7.565
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 5.435
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3826 Life

Coin: [[Life-c1b452f0]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 69/46=1.50 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +181% (need +50..+300), 1h +181% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $40,087 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 69/46=1.50 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.87 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 20.137%, max drawdown 0.0%, 30m change 7.565%, first touch neither, hypothetical exit TIME_30M 5.435% → WIN
