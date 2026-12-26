---
near_miss: "NM-2351"
symbol: "BarkLM"
contract: "0x3E10D649A89e2Ae6a830E1C27905EDe5dC84BAC0"
detected_at: "2026-12-19T14:35:14-05:00"
failed_check: "F4"
failed_detail: "buys/sells 69/55=1.25 (need >=2)"
margin_diff: -0.745
margin_diff_pct: -37.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 21.838
max_drawdown_pct: 0.0
chg_30m_pct: 21.838
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.426
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2351 BarkLM

Coin: [[BarkLM-3e10bac0]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 69/55=1.25 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +179% (need +50..+300), 1h +179% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $38,868 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 69/55=1.25 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.34 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 21.838%, max drawdown 0.0%, 30m change 21.838%, first touch TP, hypothetical exit TP 19.426% → WIN
