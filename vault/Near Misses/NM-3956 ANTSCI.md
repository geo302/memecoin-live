---
near_miss: "NM-3956"
symbol: "ANTSCI"
contract: "0xb2000000000000000000006652A752F6c46Bff30"
detected_at: "2026-12-23T15:22:32-05:00"
failed_check: "F4"
failed_detail: "buys/sells 318/230=1.38 (need >=2)"
margin_diff: -0.617
margin_diff_pct: -30.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.762
max_drawdown_pct: -93.664
chg_30m_pct: -93.664
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -16.654
hypothetical_outcome: "LOSS"
smart_wallet_count: 80
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3956 ANTSCI

Coin: [[ANTSCI-b200ff30]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 318/230=1.38 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +59.08% (need +50..+300), 1h +101% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.32 (need >=0.82)
- [[Rule F3]] PASS: liq $77,711 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 318/230=1.38 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.09 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, hp n/r]

## 30-minute tracking
status done, max gain 0.762%, max drawdown -93.664%, 30m change -93.664%, first touch SL, hypothetical exit STOP -16.654% → LOSS
