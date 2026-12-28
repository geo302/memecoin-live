---
near_miss: "NM-0366"
symbol: "BASEMINT"
contract: "0xF531F7638e717CcBeBDbD32eD5bAb586896c7b07"
detected_at: "2026-12-10T03:20:10-05:00"
failed_check: "F4"
failed_detail: "buys/sells 183/143=1.28 (need >=2)"
margin_diff: -0.72
margin_diff_pct: -36.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 19.122
max_drawdown_pct: -36.291
chg_30m_pct: -13.721
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -24.328
hypothetical_outcome: "LOSS"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0366 BASEMINT

Coin: [[BASEMINT-f5317b07]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 183/143=1.28 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +51.1% (need +50..+300), 1h +194% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.93 (need >=0.82)
- [[Rule F3]] PASS: liq $35,929 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 183/143=1.28 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.49 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 19.122%, max drawdown -36.291%, 30m change -13.721%, first touch SL, hypothetical exit STOP -24.328% → LOSS
