---
near_miss: "NM-0354"
symbol: "coc"
contract: "0xe35aF659b5406bB404C556D51A5F8eAcBB4D24A6"
detected_at: "2026-12-10T00:53:17-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.63 (need >=0.82)"
margin_diff: -0.186
margin_diff_pct: -22.68
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 11.087
max_drawdown_pct: 0.0
chg_30m_pct: 10.759
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 8.566
hypothetical_outcome: "WIN"
smart_wallet_count: 35
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0354 coc

Coin: [[coc-e35a24a6]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.63 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +88.69% (need +50..+300), 1h +209% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.63 (need >=0.82)
- [[Rule F3]] PASS: liq $20,823 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 91/42=2.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.97 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 11.087%, max drawdown 0.0%, 30m change 10.759%, first touch neither, hypothetical exit F6_TIME 8.566% → WIN
