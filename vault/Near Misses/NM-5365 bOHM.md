---
near_miss: "NM-5365"
symbol: "bOHM"
contract: "0xB200000000000000000000e35b866526eF421FE9"
detected_at: "2026-12-27T00:53:02-05:00"
failed_check: "F4"
failed_detail: "buys/sells 203/127=1.60 (need >=2)"
margin_diff: -0.402
margin_diff_pct: -20.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1.904
max_drawdown_pct: -11.168
chg_30m_pct: -5.749
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -12.927
hypothetical_outcome: "LOSS"
smart_wallet_count: 79
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-5365 bOHM

Coin: [[bOHM-b2001fe9]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 203/127=1.60 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +103% (need +50..+300), 1h +103% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.46 (need >=0.82)
- [[Rule F3]] PASS: liq $101,911 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 203/127=1.60 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.66 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, hp n/r]

## 30-minute tracking
status done, max gain 1.904%, max drawdown -11.168%, 30m change -5.749%, first touch SL, hypothetical exit STOP -12.927% → LOSS
