---
near_miss: "NM-5131"
symbol: "ATTENTION"
contract: "0xee42ebc6653a3ad88cd2352ab1aea8e6ebeffaca"
detected_at: "2026-12-26T12:18:35-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.38 (need >=0.82)"
margin_diff: -0.442
margin_diff_pct: -53.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 77.187
max_drawdown_pct: 0.0
chg_30m_pct: 77.187
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 73.679
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5131 ATTENTION

Coin: [[ATTENTION-ee42faca]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.38 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +107.76% (need +50..+300), 1h +107.76% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.38 (need >=0.82)
- [[Rule F3]] PASS: liq $26,095 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 42/20=2.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.58 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 77.187%, max drawdown 0.0%, 30m change 77.187%, first touch TP, hypothetical exit TP 73.679% → WIN
