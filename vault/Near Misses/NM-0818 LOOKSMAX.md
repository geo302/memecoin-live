---
near_miss: "NM-0818"
symbol: "LOOKSMAX"
contract: "0x62FAAF8bbf82a96Cc383177AEB381bB0E11Ed11b"
detected_at: "2026-12-15T12:53:55-05:00"
failed_check: "F4"
failed_detail: "buys/sells 96/86=1.12 (need >=2)"
margin_diff: -0.884
margin_diff_pct: -44.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 12.387
max_drawdown_pct: 0.0
chg_30m_pct: 2.784
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: 0.748
hypothetical_outcome: "WIN"
smart_wallet_count: 44
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0818 LOOKSMAX

Coin: [[LOOKSMAX-62fad11b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 96/86=1.12 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +174% (need +50..+300), 1h +174% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.96 (need >=0.82)
- [[Rule F3]] PASS: liq $34,686 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 96/86=1.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.19 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 12.387%, max drawdown 0.0%, 30m change 2.784%, first touch neither, hypothetical exit BREAKEVEN 0.748% → WIN
