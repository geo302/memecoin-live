---
near_miss: "NM-4422"
symbol: "ANTSCI"
contract: "0x0489317A612981aE7D0cDB0aF70e06C6e5d9384D"
detected_at: "2026-12-24T18:05:57-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.46 (need >=0.82)"
margin_diff: -0.359
margin_diff_pct: -43.78
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 95.443
max_drawdown_pct: -4.335
chg_30m_pct: 95.443
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.79
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-4422 ANTSCI

Coin: [[ANTSCI-0489384d]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.46 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +136% (need +50..+300), 1h +534% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.46 (need >=0.82)
- [[Rule F3]] PASS: liq $31,439 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 30/12=2.50 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.46 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 95.443%, max drawdown -4.335%, 30m change 95.443%, first touch TP, hypothetical exit TP 23.79% → WIN
