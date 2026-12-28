---
near_miss: "NM-0853"
symbol: "vibe"
contract: "0x858c2ad89957bA74ee0AEE2174de740eAaD045d5"
detected_at: "2026-12-15T16:01:56-05:00"
failed_check: "F4"
failed_detail: "buys/sells 69/63=1.10 (need >=2)"
margin_diff: -0.905
margin_diff_pct: -45.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 21.777
max_drawdown_pct: 0.0
chg_30m_pct: 12.65
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.366
hypothetical_outcome: "WIN"
smart_wallet_count: 7
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0853 vibe

Coin: [[vibe-858c45d5]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 69/63=1.10 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +137% (need +50..+300), 1h +137% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $32,470 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 69/63=1.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.03 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 21.777%, max drawdown 0.0%, 30m change 12.65%, first touch TP, hypothetical exit TP 19.366% → WIN
