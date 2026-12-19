---
near_miss: "NM-1408"
symbol: "CLANK"
contract: "0x8f43fe9C531E6738b60C5924Cb321De51a9AA8Ce"
detected_at: "2026-12-17T09:58:47-05:00"
failed_check: "F4"
failed_detail: "buys/sells 184/118=1.56 (need >=2)"
margin_diff: -0.441
margin_diff_pct: -22.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 19.791
max_drawdown_pct: -37.652
chg_30m_pct: -34.62
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -2.751
hypothetical_outcome: "LOSS"
smart_wallet_count: 80
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1408 CLANK

Coin: [[CLANK-8f43a8ce]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 184/118=1.56 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +52.37% (need +50..+300), 1h +866% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.43 (need >=0.82)
- [[Rule F3]] PASS: liq $38,144 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 184/118=1.56 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.55 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 19.791%, max drawdown -37.652%, 30m change -34.62%, first touch SL, hypothetical exit BREAKEVEN -2.751% → LOSS
