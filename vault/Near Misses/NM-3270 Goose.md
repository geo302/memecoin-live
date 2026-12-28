---
near_miss: "NM-3270"
symbol: "Goose"
contract: "0xE9f6f53882E2bAB88a67446eC59990F999B4b5f8"
detected_at: "2026-12-21T20:45:55-05:00"
failed_check: "F3"
failed_detail: "liq $17,837 (need >=$20,000; filter (c) >=$20,000 FAIL)"
margin_diff: -2163
margin_diff_pct: -10.81
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -58.933
chg_30m_pct: -58.933
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -17.983
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F3", "loss"]
---
# Near miss NM-3270 Goose

Coin: [[Goose-e9f6b5f8]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $17,837 (need >=$20,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +155% (need +50..+300), 1h +155% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] FAIL: liq $17,837 (need >=$20,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 95/37=2.57 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.97 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -58.933%, 30m change -58.933%, first touch SL, hypothetical exit STOP -17.983% → LOSS
