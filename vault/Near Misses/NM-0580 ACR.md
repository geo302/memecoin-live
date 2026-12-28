---
near_miss: "NM-0580"
symbol: "ACR"
contract: "0xCecdd5b1D7b4D1C35Dfe19C9631BbbE78112CB94"
detected_at: "2026-12-13T04:11:38-05:00"
failed_check: "F3"
failed_detail: "liq $19,117 (need >=$20,000; filter (c) >=$20,000 FAIL)"
margin_diff: -883
margin_diff_pct: -4.42
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 890.354
max_drawdown_pct: -13.786
chg_30m_pct: 890.354
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -15.493
hypothetical_outcome: "LOSS"
smart_wallet_count: 31
tags: ["near-miss", "failed/F3", "loss"]
---
# Near miss NM-0580 ACR

Coin: [[ACR-cecdcb94]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $19,117 (need >=$20,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +272% (need +50..+300), 1h +272% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.00 (need >=0.82)
- [[Rule F3]] FAIL: liq $19,117 (need >=$20,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 46/10=4.60 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 16.2 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 890.354%, max drawdown -13.786%, 30m change 890.354%, first touch SL, hypothetical exit STOP -15.493% → LOSS
