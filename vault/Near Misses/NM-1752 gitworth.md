---
near_miss: "NM-1752"
symbol: "gitworth"
contract: "0x69F8968c6f3E017DFC4EAdc68D9dCa3Bd8644b65"
detected_at: "2026-12-18T08:56:29-05:00"
failed_check: "F4"
failed_detail: "buys/sells 100/64=1.56 (need >=2)"
margin_diff: -0.438
margin_diff_pct: -21.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 2.275
max_drawdown_pct: 0.0
chg_30m_pct: 2.275
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 0.249
hypothetical_outcome: "WIN"
smart_wallet_count: 29
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1752 gitworth

Coin: [[gitworth-69f84b65]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 100/64=1.56 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +127% (need +50..+300), 1h +661% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.64 (need >=0.82)
- [[Rule F3]] PASS: liq $25,540 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 100/64=1.56 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.77 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 2.275%, max drawdown 0.0%, 30m change 2.275%, first touch neither, hypothetical exit F6_TIME 0.249% → WIN
