---
near_miss: "NM-2821"
symbol: "CAP"
contract: "0xB2000000000000000000000848cb4629186c50C3"
detected_at: "2026-12-20T14:42:07-05:00"
failed_check: "F4"
failed_detail: "buys/sells 138/113=1.22 (need >=2)"
margin_diff: -0.779
margin_diff_pct: -38.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 11.196
max_drawdown_pct: -36.344
chg_30m_pct: 4.835
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -11.209
hypothetical_outcome: "LOSS"
smart_wallet_count: 80
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2821 CAP

Coin: [[CAP-b20050c3]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 138/113=1.22 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +57.58% (need +50..+300), 1h +190% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.77 (need >=0.82)
- [[Rule F3]] PASS: liq $60,737 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 138/113=1.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.21 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, top10 18.1%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 11.196%, max drawdown -36.344%, 30m change 4.835%, first touch SL, hypothetical exit STOP -11.209% → LOSS
