---
near_miss: "NM-0423"
symbol: "PAM"
contract: "0xB2000000000000000000008b57dE588E9d806947"
detected_at: "2026-12-11T13:05:50-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.36 (need >=0.82)"
margin_diff: -0.458
margin_diff_pct: -55.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 95.768
max_drawdown_pct: -0.692
chg_30m_pct: 88.555
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.066
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0423 PAM

Coin: [[PAM-b2006947]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.36 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +160% (need +50..+300), 1h +160% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.36 (need >=0.82)
- [[Rule F3]] PASS: liq $32,158 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 25/4=6.25 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 19.36 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 95.768%, max drawdown -0.692%, 30m change 88.555%, first touch TP, hypothetical exit TP 23.066% → WIN
