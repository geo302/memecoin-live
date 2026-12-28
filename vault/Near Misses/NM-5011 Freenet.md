---
near_miss: "NM-5011"
symbol: "Freenet"
contract: "0x8966CfA68f153Ed1f90a3352F5b9829779Ab8fbb"
detected_at: "2026-12-26T05:03:38-05:00"
failed_check: "F4"
failed_detail: "buys/sells 91/70=1.30 (need >=2)"
margin_diff: -0.7
margin_diff_pct: -35.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 12.353
max_drawdown_pct: 0.0
chg_30m_pct: 12.353
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 10.128
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-5011 Freenet

Coin: [[Freenet-89668fbb]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 91/70=1.30 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +262% (need +50..+300), 1h +262% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.05 (need >=0.82)
- [[Rule F3]] PASS: liq $44,581 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 91/70=1.30 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.65 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 12.353%, max drawdown 0.0%, 30m change 12.353%, first touch neither, hypothetical exit TIME_30M 10.128% → WIN
