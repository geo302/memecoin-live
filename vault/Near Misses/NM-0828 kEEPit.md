---
near_miss: "NM-0828"
symbol: "kEEPit"
contract: "0x8A2238a7b31bA74f5551545EAaf4642B3180c3fF"
detected_at: "2026-12-15T13:40:25-05:00"
failed_check: "F4"
failed_detail: "buys/sells 86/72=1.19 (need >=2)"
margin_diff: -0.806
margin_diff_pct: -40.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 3.67
max_drawdown_pct: -0.197
chg_30m_pct: 3.67
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 1.617
hypothetical_outcome: "WIN"
smart_wallet_count: 7
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0828 kEEPit

Coin: [[kEEPit-8a22c3ff]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 86/72=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +189% (need +50..+300), 1h +189% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $35,880 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 86/72=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.31 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 3.67%, max drawdown -0.197%, 30m change 3.67%, first touch neither, hypothetical exit F6_TIME 1.617% → WIN
