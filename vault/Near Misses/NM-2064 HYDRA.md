---
near_miss: "NM-2064"
symbol: "HYDRA"
contract: "0xB20000000000000000000065ed91aad9B9c8a833"
detected_at: "2026-12-19T00:53:28-05:00"
failed_check: "F1"
failed_detail: "5m +16.01% (need +50..+300), 1h +543% (need <= +3500)"
margin_diff: -33.99
margin_diff_pct: -67.98
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 23.402
max_drawdown_pct: -6.777
chg_30m_pct: 23.402
tp_before_sl: true
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -5.884
hypothetical_outcome: "LOSS"
smart_wallet_count: 36
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-2064 HYDRA

Coin: [[HYDRA-b200a833]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +16.01% (need +50..+300), 1h +543% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +16.01% (need +50..+300), 1h +543% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.13 (need >=0.82)
- [[Rule F3]] PASS: liq $34,475 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 502/240=2.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.32 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 23.402%, max drawdown -6.777%, 30m change 23.402%, first touch TP, hypothetical exit F6_TIME -5.884% → LOSS
