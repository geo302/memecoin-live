---
near_miss: "NM-4658"
symbol: "HELP"
contract: "0x542a00dCB832F845425afaa45E4be12e97B76258"
detected_at: "2026-12-25T08:10:14-05:00"
failed_check: "F4"
failed_detail: "buys/sells 70/54=1.30 (need >=2)"
margin_diff: -0.704
margin_diff_pct: -35.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 21.332
max_drawdown_pct: 0.0
chg_30m_pct: 21.332
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 18.929
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4658 HELP

Coin: [[HELP-542a6258]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 70/54=1.30 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +171% (need +50..+300), 1h +171% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $39,401 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 70/54=1.30 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.43 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 21.332%, max drawdown 0.0%, 30m change 21.332%, first touch TP, hypothetical exit TP 18.929% → WIN
