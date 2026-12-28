---
near_miss: "NM-4770"
symbol: "Daughter"
contract: "0x9447A1A1d261A2EEf2973a876a259830A0faF7CD"
detected_at: "2026-12-25T16:12:22-05:00"
failed_check: "F4"
failed_detail: "buys/sells 84/66=1.27 (need >=2)"
margin_diff: -0.727
margin_diff_pct: -36.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 26.965
max_drawdown_pct: 0.0
chg_30m_pct: 26.563
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 24.451
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4770 Daughter

Coin: [[Daughter-9447f7cd]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 84/66=1.27 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +195% (need +50..+300), 1h +195% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $40,629 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 84/66=1.27 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.49 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 26.965%, max drawdown 0.0%, 30m change 26.563%, first touch TP, hypothetical exit TP 24.451% → WIN
