---
near_miss: "NM-1578"
symbol: "Ollie"
contract: "0xBC76187Aa2e5b2E3F89EBf12392808a5b7064d71"
detected_at: "2026-12-17T19:55:24-05:00"
failed_check: "F4"
failed_detail: "buys/sells 64/53=1.21 (need >=2)"
margin_diff: -0.792
margin_diff_pct: -39.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 69.001
max_drawdown_pct: 0.0
chg_30m_pct: 69.001
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 65.655
hypothetical_outcome: "WIN"
smart_wallet_count: 29
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1578 Ollie

Coin: [[Ollie-bc764d71]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 64/53=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +146% (need +50..+300), 1h +146% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $34,211 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 64/53=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.26 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 69.001%, max drawdown 0.0%, 30m change 69.001%, first touch TP, hypothetical exit TP 65.655% → WIN
