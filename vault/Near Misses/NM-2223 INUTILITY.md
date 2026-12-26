---
near_miss: "NM-2223"
symbol: "INUTILITY"
contract: "0x48F235C977C9f155C4011651c42620ED39633E98"
detected_at: "2026-12-19T08:20:07-05:00"
failed_check: "F4"
failed_detail: "buys/sells 76/59=1.29 (need >=2)"
margin_diff: -0.712
margin_diff_pct: -35.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 3.384
max_drawdown_pct: -15.454
chg_30m_pct: -0.79
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -17.128
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2223 INUTILITY

Coin: [[INUTILITY-48f23e98]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 76/59=1.29 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +202% (need +50..+300), 1h +202% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $40,830 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 76/59=1.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.5 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 3.384%, max drawdown -15.454%, 30m change -0.79%, first touch SL, hypothetical exit STOP -17.128% → LOSS
