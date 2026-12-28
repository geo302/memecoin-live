---
near_miss: "NM-1382"
symbol: "Humanoit"
contract: "0x315d96054DEd347Dca214b72be3E527E535d3deE"
detected_at: "2026-12-17T08:03:45-05:00"
failed_check: "F4"
failed_detail: "buys/sells 65/59=1.10 (need >=2)"
margin_diff: -0.898
margin_diff_pct: -44.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 40.865
max_drawdown_pct: 0.0
chg_30m_pct: 31.33
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 38.076
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1382 Humanoit

Coin: [[Humanoit-315d3dee]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 65/59=1.10 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +131% (need +50..+300), 1h +131% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $32,913 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 65/59=1.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.06 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [top10 24.0%, hp n/r]

## 30-minute tracking
status done, max gain 40.865%, max drawdown 0.0%, 30m change 31.33%, first touch TP, hypothetical exit TP 38.076% → WIN
