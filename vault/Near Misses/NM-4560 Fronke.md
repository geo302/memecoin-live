---
near_miss: "NM-4560"
symbol: "Fronke"
contract: "0x4e961A3849C2Ec9Bb5B0D5f87831CabcE64AfBFB"
detected_at: "2026-12-25T02:01:21-05:00"
failed_check: "F4"
failed_detail: "buys/sells 74/56=1.32 (need >=2)"
margin_diff: -0.679
margin_diff_pct: -33.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 27.231
max_drawdown_pct: -5.547
chg_30m_pct: 8.422
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 24.712
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4560 Fronke

Coin: [[Fronke-4e96fbfb]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 74/56=1.32 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +236% (need +50..+300), 1h +236% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] PASS: liq $43,330 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 74/56=1.32 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.63 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 27.231%, max drawdown -5.547%, 30m change 8.422%, first touch TP, hypothetical exit TP 24.712% → WIN
