---
near_miss: "NM-0487"
symbol: "BSTONK"
contract: "0xd717e62Bc4620528Af4fa1F64CAee14d7E74674F"
detected_at: "2026-12-12T14:09:57-05:00"
failed_check: "F3"
failed_detail: "liq $16,549 (need >=$20,000; filter (c) >=$20,000 FAIL)"
margin_diff: -3451
margin_diff_pct: -17.26
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 17.36
max_drawdown_pct: -97.344
chg_30m_pct: -97.342
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -4.332
hypothetical_outcome: "LOSS"
smart_wallet_count: 3
tags: ["near-miss", "failed/F3", "loss"]
---
# Near miss NM-0487 BSTONK

Coin: [[BSTONK-d717674f]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $16,549 (need >=$20,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +135% (need +50..+300), 1h +3321% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 3.98 (need >=0.82)
- [[Rule F3]] FAIL: liq $16,549 (need >=$20,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 185/73=2.53 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.07 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 17.36%, max drawdown -97.344%, 30m change -97.342%, first touch SL, hypothetical exit BREAKEVEN -4.332% → LOSS
