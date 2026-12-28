---
near_miss: "NM-0267"
symbol: "你好"
contract: "0x87830F2d4A388cEAa968ab075bCbe7693cb75f1A"
detected_at: "2026-12-08T06:08:24-05:00"
failed_check: "F4"
failed_detail: "buys/sells 347/238=1.46 (need >=2)"
margin_diff: -0.542
margin_diff_pct: -27.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 31.343
max_drawdown_pct: -92.898
chg_30m_pct: -92.898
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -11.856
hypothetical_outcome: "LOSS"
smart_wallet_count: 78
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0267 coin

Coin: [[coin-87835f1a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 347/238=1.46 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +50.44% (need +50..+300), 1h +1328% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 4.02 (need >=0.82)
- [[Rule F3]] PASS: liq $37,985 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 347/238=1.46 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.92 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 31.343%, max drawdown -92.898%, 30m change -92.898%, first touch SL, hypothetical exit STOP -11.856% → LOSS
