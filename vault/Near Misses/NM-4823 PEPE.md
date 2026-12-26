---
near_miss: "NM-4823"
symbol: "PEPE++"
contract: "0x96434F2A952c312Dc9c0c2b80121f3682dEE191e"
detected_at: "2026-12-25T19:19:42-05:00"
failed_check: "F4"
failed_detail: "buys/sells 64/47=1.36 (need >=2)"
margin_diff: -0.638
margin_diff_pct: -31.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 12.765
max_drawdown_pct: 0.0
chg_30m_pct: 12.765
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 10.532
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4823 PEPE

Coin: [[PEPE-9643191e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 64/47=1.36 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +194% (need +50..+300), 1h +194% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $40,808 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 64/47=1.36 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.61 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 12.765%, max drawdown 0.0%, 30m change 12.765%, first touch neither, hypothetical exit TIME_30M 10.532% → WIN
