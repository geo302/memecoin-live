---
near_miss: "NM-5118"
symbol: "Happyfeet"
contract: "0x76fc13ed56b18c26d840c470c651b176a075194f"
detected_at: "2026-12-26T11:38:57-05:00"
failed_check: "F4"
failed_detail: "buys/sells 57/36=1.58 (need >=2)"
margin_diff: -0.417
margin_diff_pct: -20.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 39.911
max_drawdown_pct: 0.0
chg_30m_pct: 39.911
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 24.91
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-5118 Happyfeet

Coin: [[Happyfeet-76fc194f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 57/36=1.58 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +161.82% (need +50..+300), 1h +161.82% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $26,975 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 57/36=1.58 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.12 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 39.911%, max drawdown 0.0%, 30m change 39.911%, first touch TP, hypothetical exit TP 24.91% → WIN
