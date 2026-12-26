---
near_miss: "NM-2930"
symbol: "QUADRA"
contract: "0xB200000000000000000000c040a30A3f2a66ee38"
detected_at: "2026-12-20T20:26:41-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.30 (need >=0.82)"
margin_diff: -0.524
margin_diff_pct: -63.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 12.125
max_drawdown_pct: -37.759
chg_30m_pct: -37.496
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -38.991
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-2930 QUADRA

Coin: [[QUADRA-b200ee38]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.30 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +126% (need +50..+300), 1h +126% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.30 (need >=0.82)
- [[Rule F3]] PASS: liq $60,909 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 28/5=5.60 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 19.3 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 12.125%, max drawdown -37.759%, 30m change -37.496%, first touch SL, hypothetical exit BREAKEVEN -38.991% → LOSS
