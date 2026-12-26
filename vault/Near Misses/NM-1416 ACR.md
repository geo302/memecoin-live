---
near_miss: "NM-1416"
symbol: "ACR"
contract: "0x07ae9480213A5bCbF8Db492bB200FeFf2347e87E"
detected_at: "2026-12-17T10:30:33-05:00"
failed_check: "F4"
failed_detail: "buys/sells 118/77=1.53 (need >=2)"
margin_diff: -0.468
margin_diff_pct: -23.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 4.63
max_drawdown_pct: -33.119
chg_30m_pct: -33.119
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -16.826
hypothetical_outcome: "LOSS"
smart_wallet_count: 29
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1416 ACR

Coin: [[ACR-07aee87e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 118/77=1.53 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +60.53% (need +50..+300), 1h +268% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] PASS: liq $45,340 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 118/77=1.53 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.96 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, top10 21.5%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 4.63%, max drawdown -33.119%, 30m change -33.119%, first touch SL, hypothetical exit STOP -16.826% → LOSS
