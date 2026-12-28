---
near_miss: "NM-4641"
symbol: "HELP"
contract: "0xE2418260fa2c93d75C6c6d47ce77cd716792BBeD"
detected_at: "2026-12-25T07:13:58-05:00"
failed_check: "F4"
failed_detail: "buys/sells 77/62=1.24 (need >=2)"
margin_diff: -0.758
margin_diff_pct: -37.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 28.982
max_drawdown_pct: -2.061
chg_30m_pct: 28.982
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 26.428
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4641 HELP

Coin: [[HELP-e241bbed]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 77/62=1.24 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +164% (need +50..+300), 1h +164% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.10 (need >=0.82)
- [[Rule F3]] PASS: liq $39,502 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 77/62=1.24 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.58 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 28.982%, max drawdown -2.061%, 30m change 28.982%, first touch TP, hypothetical exit TP 26.428% → WIN
