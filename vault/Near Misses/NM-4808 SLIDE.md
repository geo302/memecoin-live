---
near_miss: "NM-4808"
symbol: "SLIDE"
contract: "0x1bDED463fE5AE6C26861c5981E227fFa51d55e93"
detected_at: "2026-12-25T18:30:00-05:00"
failed_check: "F4"
failed_detail: "buys/sells 80/62=1.29 (need >=2)"
margin_diff: -0.71
margin_diff_pct: -35.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 32.186
max_drawdown_pct: 0.0
chg_30m_pct: 12.764
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 29.569
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4808 SLIDE

Coin: [[SLIDE-1bde5e93]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 80/62=1.29 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +202% (need +50..+300), 1h +202% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.06 (need >=0.82)
- [[Rule F3]] PASS: liq $41,489 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 80/62=1.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.64 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 32.186%, max drawdown 0.0%, 30m change 12.764%, first touch TP, hypothetical exit TP 29.569% → WIN
