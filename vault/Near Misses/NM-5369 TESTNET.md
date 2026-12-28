---
near_miss: "NM-5369"
symbol: "TESTNET"
contract: "0x23290e1FFEe8e85cdC0a4b35916D6e1A6c2E71E4"
detected_at: "2026-12-27T01:21:19-05:00"
failed_check: "F8"
failed_detail: "F8 FAIL recheck 32s: STALE re-quote: identical to scout on price+liq+txns after 2 cache-busted fetches"
margin_diff: null
margin_diff_pct: null
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: 0.0
chg_30m_pct: 0.0
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.98
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F8", "loss"]
---
# Near miss NM-5369 TESTNET

Coin: [[TESTNET-232971e4]]  ·  Failed only: [[Rule F8]]  ·  [[Near Misses]]

Never traded. Failed **F8**: F8 FAIL recheck 32s: STALE re-quote: identical to scout on price+liq+txns after 2 cache-busted fetches

## All checks
- [[Rule F1]] PASS: 5m +290% (need +50..+300), 1h +386% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.04 (need >=0.82)
- [[Rule F3]] PASS: liq $22,600 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 73/36=2.03 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.1 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]
- [[Rule F8]] FAIL: F8 FAIL recheck 32s: STALE re-quote: identical to scout on price+liq+txns after 2 cache-busted fetches

## 30-minute tracking
status done, max gain 0.0%, max drawdown 0.0%, 30m change 0.0%, first touch neither, hypothetical exit F6_TIME -1.98% → LOSS
