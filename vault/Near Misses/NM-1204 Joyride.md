---
near_miss: "NM-1204"
symbol: "Joyride"
contract: "0xfa0660a647508817770f86Ce89A641e0D9F2fFF2"
detected_at: "2026-12-16T20:12:30-05:00"
failed_check: "F4"
failed_detail: "buys/sells 75/70=1.07 (need >=2)"
margin_diff: -0.929
margin_diff_pct: -46.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 44.64
max_drawdown_pct: 0.0
chg_30m_pct: 44.64
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 41.384
hypothetical_outcome: "WIN"
smart_wallet_count: 38
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1204 Joyride

Coin: [[Joyride-fa06fff2]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 75/70=1.07 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +141% (need +50..+300), 1h +141% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] PASS: liq $32,206 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 75/70=1.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.12 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 44.64%, max drawdown 0.0%, 30m change 44.64%, first touch TP, hypothetical exit TP 41.384% → WIN
