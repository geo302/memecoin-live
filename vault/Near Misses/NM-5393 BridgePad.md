---
near_miss: "NM-5393"
symbol: "BridgePad"
contract: "0x650643FcC16F31d26c39727C9D6c8c65594fF033"
detected_at: "2026-12-27T07:25:08-05:00"
failed_check: "F4"
failed_detail: "buys/sells 90/70=1.29 (need >=2)"
margin_diff: -0.714
margin_diff_pct: -35.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 5.873
max_drawdown_pct: -18.976
chg_30m_pct: 5.873
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -20.58
hypothetical_outcome: "LOSS"
smart_wallet_count: 30
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-5393 BridgePad

Coin: [[BridgePad-6506f033]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 90/70=1.29 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +233% (need +50..+300), 1h +233% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.07 (need >=0.82)
- [[Rule F3]] PASS: liq $43,686 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 90/70=1.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.64 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 5.873%, max drawdown -18.976%, 30m change 5.873%, first touch SL, hypothetical exit STOP -20.58% → LOSS
