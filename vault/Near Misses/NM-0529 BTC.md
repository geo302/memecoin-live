---
near_miss: "NM-0529"
symbol: "BTC"
contract: "0x1FE4d94F39be7c1344a49e913ecC6F0FA4b7B3c6"
detected_at: "2026-12-12T20:15:01-05:00"
failed_check: "F1"
failed_detail: "5m +450% (need +50..+300), 1h +450% (need <= +3500)"
margin_diff: 150.0
margin_diff_pct: 50.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 18.402
max_drawdown_pct: 0.0
chg_30m_pct: 17.413
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 15.088
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0529 BTC

Coin: [[BTC-1fe4b3c6]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +450% (need +50..+300), 1h +450% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +450% (need +50..+300), 1h +450% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.82 (need >=0.82)
- [[Rule F3]] PASS: liq $22,326 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 52/25=2.08 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.98 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 18.402%, max drawdown 0.0%, 30m change 17.413%, first touch neither, hypothetical exit TIME_30M 15.088% → WIN
