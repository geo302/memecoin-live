---
near_miss: "NM-3490"
symbol: "BARO"
contract: "0xAEa384F5da2b5A678B3EB4DCB89e3a5cC4099028"
detected_at: "2026-12-22T09:10:34-05:00"
failed_check: "F1"
failed_detail: "5m +12.19% (need +50..+300), 1h +447% (need <= +3500)"
margin_diff: -37.81
margin_diff_pct: -75.62
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 33.009
max_drawdown_pct: -0.723
chg_30m_pct: 26.527
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 24.51
hypothetical_outcome: "WIN"
smart_wallet_count: 74
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-3490 BARO

Coin: [[BARO-aea39028]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +12.19% (need +50..+300), 1h +447% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +12.19% (need +50..+300), 1h +447% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.32 (need >=0.82)
- [[Rule F3]] PASS: liq $54,020 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 250/124=2.02 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.4 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, hp n/r]

## 30-minute tracking
status done, max gain 33.009%, max drawdown -0.723%, 30m change 26.527%, first touch TP, hypothetical exit TP 24.51% → WIN
