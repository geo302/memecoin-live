---
near_miss: "NM-3100"
symbol: "ADA"
contract: "0x52c60Aa13bB6E64113DA72fEe10fD92EC2FA8655"
detected_at: "2026-12-21T09:41:01-05:00"
failed_check: "F4"
failed_detail: "buys/sells 88/91=0.97 (need >=2)"
margin_diff: -1.033
margin_diff_pct: -51.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 13.793
max_drawdown_pct: 0.0
chg_30m_pct: 13.793
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 11.54
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3100 ADA

Coin: [[ADA-52c68655]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 88/91=0.97 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +207% (need +50..+300), 1h +207% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.09 (need >=0.82)
- [[Rule F3]] PASS: liq $39,005 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 88/91=0.97 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.02 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 13.793%, max drawdown 0.0%, 30m change 13.793%, first touch neither, hypothetical exit TIME_30M 11.54% → WIN
