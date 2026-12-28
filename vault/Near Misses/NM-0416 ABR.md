---
near_miss: "NM-0416"
symbol: "ABR"
contract: "0xAe5DC5ddA20cae103cD161CD191496E446A3FBFF"
detected_at: "2026-12-11T10:10:08-05:00"
failed_check: "F4"
failed_detail: "buys/sells 345/202=1.71 (need >=2)"
margin_diff: -0.292
margin_diff_pct: -14.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 25.106
max_drawdown_pct: -54.743
chg_30m_pct: 25.106
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -17.872
hypothetical_outcome: "LOSS"
smart_wallet_count: 79
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0416 ABR

Coin: [[ABR-ae5dfbff]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 345/202=1.71 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +53.06% (need +50..+300), 1h +3172% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 3.26 (need >=0.82)
- [[Rule F3]] PASS: liq $52,365 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 345/202=1.71 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.42 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 25.106%, max drawdown -54.743%, 30m change 25.106%, first touch SL, hypothetical exit STOP -17.872% → LOSS
