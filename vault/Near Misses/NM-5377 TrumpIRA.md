---
near_miss: "NM-5377"
symbol: "TrumpIRA"
contract: "0xf02C9500d0540834caa93C048dB1B25683f597e8"
detected_at: "2026-12-27T01:56:54-05:00"
failed_check: "F1"
failed_detail: "5m +398% (need +50..+300), 1h +398% (need <= +3500)"
margin_diff: 98.0
margin_diff_pct: 32.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 8.941
max_drawdown_pct: -4.934
chg_30m_pct: 8.941
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 6.784
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-5377 TrumpIRA

Coin: [[TrumpIRA-f02c97e8]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +398% (need +50..+300), 1h +398% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +398% (need +50..+300), 1h +398% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.63 (need >=0.82)
- [[Rule F3]] PASS: liq $22,992 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 107/53=2.02 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.66 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 8.941%, max drawdown -4.934%, 30m change 8.941%, first touch neither, hypothetical exit F6_TIME 6.784% → WIN
