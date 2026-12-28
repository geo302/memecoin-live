---
near_miss: "NM-5399"
symbol: "TMP"
contract: "0xb2000000000000000000006679F9a02a163dBe19"
detected_at: "2026-12-27T09:50:27-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.49 (need >=0.82)"
margin_diff: -0.332
margin_diff_pct: -40.49
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 152.763
max_drawdown_pct: -12.913
chg_30m_pct: 139.683
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -14.638
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-5399 TMP

Coin: [[TMP-b200be19]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.49 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +125% (need +50..+300), 1h +125% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.49 (need >=0.82)
- [[Rule F3]] PASS: liq $32,023 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 30/7=4.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 18.06 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 152.763%, max drawdown -12.913%, 30m change 139.683%, first touch SL, hypothetical exit BREAKEVEN -14.638% → LOSS
