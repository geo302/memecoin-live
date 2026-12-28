---
near_miss: "NM-3967"
symbol: "VIOLET"
contract: "0xF1fcE85F33d83a25afe918a94198C79440feC87A"
detected_at: "2026-12-23T16:00:11-05:00"
failed_check: "F4"
failed_detail: "buys/sells 78/66=1.18 (need >=2)"
margin_diff: -0.818
margin_diff_pct: -40.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 37.854
max_drawdown_pct: -3.724
chg_30m_pct: 37.854
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 32.128
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3967 VIOLET

Coin: [[VIOLET-f1fcc87a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 78/66=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +215% (need +50..+300), 1h +215% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.15 (need >=0.82)
- [[Rule F3]] PASS: liq $40,599 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 78/66=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.52 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 37.854%, max drawdown -3.724%, 30m change 37.854%, first touch TP, hypothetical exit TP 32.128% → WIN
