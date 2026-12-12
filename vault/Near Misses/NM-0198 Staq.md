---
near_miss: "NM-0198"
symbol: "Staq"
contract: "0xBb6400197Ad577Fc8978D8Acb209457D2C0cF5b5"
detected_at: "2026-12-07T14:19:09-05:00"
failed_check: "F4"
failed_detail: "buys/sells 176/130=1.35 (need >=2)"
margin_diff: -0.646
margin_diff_pct: -32.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 42.638
max_drawdown_pct: -23.184
chg_30m_pct: 14.678
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -24.706
hypothetical_outcome: "LOSS"
smart_wallet_count: 40
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0198 Staq

Coin: [[Staq-bb64f5b5]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 176/130=1.35 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +61.12% (need +50..+300), 1h +1066% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.92 (need >=0.82)
- [[Rule F3]] PASS: liq $31,366 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 176/130=1.35 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.63 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 42.638%, max drawdown -23.184%, 30m change 14.678%, first touch SL, hypothetical exit STOP -24.706% → LOSS
