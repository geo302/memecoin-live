---
near_miss: "NM-0455"
symbol: "ACR"
contract: "0x22a4D11ea9A1c038C0DA1E6ec58EC40471C38C9c"
detected_at: "2026-12-12T07:58:31-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.79 (need >=0.82)"
margin_diff: -0.029
margin_diff_pct: -3.54
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 35.757
max_drawdown_pct: -10.06
chg_30m_pct: 20.196
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -11.841
hypothetical_outcome: "LOSS"
smart_wallet_count: 20
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-0455 ACR

Coin: [[ACR-22a48c9c]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.79 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +74.34% (need +50..+300), 1h +262% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.79 (need >=0.82)
- [[Rule F3]] PASS: liq $20,610 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 40/13=3.08 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.95 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 35.757%, max drawdown -10.06%, 30m change 20.196%, first touch SL, hypothetical exit STOP -11.841% → LOSS
