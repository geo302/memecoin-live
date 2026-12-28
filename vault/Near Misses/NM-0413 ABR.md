---
near_miss: "NM-0413"
symbol: "ABR"
contract: "0xAe5DC5ddA20cae103cD161CD191496E446A3FBFF"
detected_at: "2026-12-11T09:33:07-05:00"
failed_check: "F3"
failed_detail: "liq $16,511 (need >=$20,000; filter (c) >=$20,000 FAIL)"
margin_diff: -3489
margin_diff_pct: -17.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 591.272
max_drawdown_pct: -9.249
chg_30m_pct: 505.732
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -11.046
hypothetical_outcome: "LOSS"
smart_wallet_count: 19
tags: ["near-miss", "failed/F3", "loss"]
---
# Near miss NM-0413 ABR

Coin: [[ABR-ae5dfbff]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $16,511 (need >=$20,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +162% (need +50..+300), 1h +356% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.45 (need >=0.82)
- [[Rule F3]] FAIL: liq $16,511 (need >=$20,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 58/23=2.52 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.5 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 591.272%, max drawdown -9.249%, 30m change 505.732%, first touch SL, hypothetical exit STOP -11.046% → LOSS
