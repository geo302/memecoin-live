---
near_miss: "NM-3631"
symbol: "dih"
contract: "0xF51dA6f4291C56E47748B1a1Bb3EBf4a46bAB81d"
detected_at: "2026-12-22T18:45:01-05:00"
failed_check: "F4"
failed_detail: "buys/sells 63/54=1.17 (need >=2)"
margin_diff: -0.833
margin_diff_pct: -41.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 66.291
max_drawdown_pct: 0.0
chg_30m_pct: 63.758
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 62.998
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3631 dih

Coin: [[dih-f51db81d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 63/54=1.17 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +145% (need +50..+300), 1h +145% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] PASS: liq $36,401 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 63/54=1.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.31 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 66.291%, max drawdown 0.0%, 30m change 63.758%, first touch TP, hypothetical exit TP 62.998% → WIN
