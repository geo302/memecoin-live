---
near_miss: "NM-1537"
symbol: "Neuralink"
contract: "0xf2Bc046adF2bf0dbE58c68eEb1b662dd2dcB5e94"
detected_at: "2026-12-17T17:29:43-05:00"
failed_check: "F4"
failed_detail: "buys/sells 66/51=1.29 (need >=2)"
margin_diff: -0.706
margin_diff_pct: -35.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 39.698
max_drawdown_pct: 0.0
chg_30m_pct: 36.683
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 36.932
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1537 Neuralink

Coin: [[Neuralink-f2bc5e94]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 66/51=1.29 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +151% (need +50..+300), 1h +151% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $35,168 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 66/51=1.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.45 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 39.698%, max drawdown 0.0%, 30m change 36.683%, first touch TP, hypothetical exit TP 36.932% → WIN
