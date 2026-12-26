---
near_miss: "NM-2775"
symbol: "CAP"
contract: "0xB200000000000000000000eea8fAb8519eC7ceFc"
detected_at: "2026-12-20T12:39:49-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.33 (need >=0.82)"
margin_diff: -0.488
margin_diff_pct: -59.51
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 96.349
max_drawdown_pct: -6.375
chg_30m_pct: 96.349
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 43.749
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-2775 CAP

Coin: [[CAP-b200cefc]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.33 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +197% (need +50..+300), 1h +197% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.33 (need >=0.82)
- [[Rule F3]] PASS: liq $28,432 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 27/10=2.70 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.73 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 96.349%, max drawdown -6.375%, 30m change 96.349%, first touch TP, hypothetical exit TP 43.749% → WIN
