---
near_miss: "NM-4857"
symbol: "KINGDOM"
contract: "0xeC13Dac104A04515f921c76f6E82eF9Ad2DF7A36"
detected_at: "2026-12-25T20:52:32-05:00"
failed_check: "F4"
failed_detail: "buys/sells 60/50=1.20 (need >=2)"
margin_diff: -0.8
margin_diff_pct: -40.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 58.957
max_drawdown_pct: 0.0
chg_30m_pct: 58.957
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.109
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4857 KINGDOM

Coin: [[KINGDOM-ec137a36]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 60/50=1.20 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +166% (need +50..+300), 1h +166% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $39,024 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 60/50=1.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.24 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 58.957%, max drawdown 0.0%, 30m change 58.957%, first touch TP, hypothetical exit TP 22.109% → WIN
