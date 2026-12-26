---
near_miss: "NM-2027"
symbol: "Santa"
contract: "0xdEC47Be9BD25af8110133A090b41EbE55f6a0fa6"
detected_at: "2026-12-18T23:20:03-05:00"
failed_check: "F4"
failed_detail: "buys/sells 68/62=1.10 (need >=2)"
margin_diff: -0.903
margin_diff_pct: -45.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 38.327
max_drawdown_pct: 0.0
chg_30m_pct: 38.327
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 35.588
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2027 Santa

Coin: [[Santa-dec40fa6]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 68/62=1.10 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +184% (need +50..+300), 1h +184% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $39,504 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 68/62=1.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.03 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 38.327%, max drawdown 0.0%, 30m change 38.327%, first touch TP, hypothetical exit TP 35.588% → WIN
