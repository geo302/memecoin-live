---
near_miss: "NM-3021"
symbol: "HYDRA"
contract: "0xE0ba64ed617Ef1D449Ed427f12781487F836A94d"
detected_at: "2026-12-21T03:08:44-05:00"
failed_check: "F3"
failed_detail: "liq $15,535 (need >=$20,000; filter (c) >=$20,000 FAIL)"
margin_diff: -4465
margin_diff_pct: -22.32
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 199.749
max_drawdown_pct: -96.843
chg_30m_pct: -96.843
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 24.362
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F3", "win"]
---
# Near miss NM-3021 HYDRA

Coin: [[HYDRA-e0baa94d]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $15,535 (need >=$20,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +71.77% (need +50..+300), 1h +2756% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 4.64 (need >=0.82)
- [[Rule F3]] FAIL: liq $15,535 (need >=$20,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 237/97=2.44 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.89 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 199.749%, max drawdown -96.843%, 30m change -96.843%, first touch TP, hypothetical exit TP 24.362% → WIN
