---
near_miss: "NM-3947"
symbol: "Ollie"
contract: "0x84dd80Cd6e4c6C27BbafE585e9886Aa527bB8b6f"
detected_at: "2026-12-23T14:52:59-05:00"
failed_check: "F4"
failed_detail: "buys/sells 56/41=1.37 (need >=2)"
margin_diff: -0.634
margin_diff_pct: -31.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 59.858
max_drawdown_pct: -6.241
chg_30m_pct: 59.858
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 56.693
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3947 Ollie

Coin: [[Ollie-84dd8b6f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 56/41=1.37 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +130% (need +50..+300), 1h +130% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.82 (need >=0.82)
- [[Rule F3]] PASS: liq $35,833 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 56/41=1.37 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.56 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 59.858%, max drawdown -6.241%, 30m change 59.858%, first touch TP, hypothetical exit TP 56.693% → WIN
