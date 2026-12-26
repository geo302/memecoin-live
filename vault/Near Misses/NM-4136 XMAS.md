---
near_miss: "NM-4136"
symbol: "XMAS"
contract: "0x5B05ADE88F8A15F69EDBe78422f712330aEF75A8"
detected_at: "2026-12-24T02:12:47-05:00"
failed_check: "F4"
failed_detail: "buys/sells 71/63=1.13 (need >=2)"
margin_diff: -0.873
margin_diff_pct: -43.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 305786063.522
max_drawdown_pct: 0.0
chg_30m_pct: 305786063.522
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 299730891.967
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4136 XMAS

Coin: [[XMAS-5b0575a8]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 71/63=1.13 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +147% (need +50..+300), 1h +147% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.99 (need >=0.82)
- [[Rule F3]] PASS: liq $36,446 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 71/63=1.13 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.24 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 305786063.522%, max drawdown 0.0%, 30m change 305786063.522%, first touch TP, hypothetical exit TP 299730891.967% → WIN
