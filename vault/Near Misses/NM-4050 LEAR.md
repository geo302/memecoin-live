---
near_miss: "NM-4050"
symbol: "LEAR"
contract: "0x9cb06004836309Bf734f278f96EABceAB0ec9301"
detected_at: "2026-12-23T21:30:03-05:00"
failed_check: "F4"
failed_detail: "buys/sells 80/62=1.29 (need >=2)"
margin_diff: -0.71
margin_diff_pct: -35.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 29.44
max_drawdown_pct: 0.0
chg_30m_pct: 29.44
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 24.634
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4050 LEAR

Coin: [[LEAR-9cb09301]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 80/62=1.29 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +189% (need +50..+300), 1h +189% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.02 (need >=0.82)
- [[Rule F3]] PASS: liq $39,118 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 80/62=1.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.6 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 29.44%, max drawdown 0.0%, 30m change 29.44%, first touch TP, hypothetical exit TP 24.634% → WIN
