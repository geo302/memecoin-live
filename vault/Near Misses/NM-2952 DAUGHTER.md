---
near_miss: "NM-2952"
symbol: "DAUGHTER"
contract: "0xb74C7E79c8a03291172dfad1Ec6f0A21D037216F"
detected_at: "2026-12-20T21:54:09-05:00"
failed_check: "F4"
failed_detail: "buys/sells 65/59=1.10 (need >=2)"
margin_diff: -0.898
margin_diff_pct: -44.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 30.16
max_drawdown_pct: 0.0
chg_30m_pct: 30.16
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 27.582
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2952 DAUGHTER

Coin: [[DAUGHTER-b74c216f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 65/59=1.10 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +155% (need +50..+300), 1h +155% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $36,138 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 65/59=1.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.04 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 30.16%, max drawdown 0.0%, 30m change 30.16%, first touch TP, hypothetical exit TP 27.582% → WIN
