---
near_miss: "NM-0285"
symbol: "Quant"
contract: "0x4D060fD36654b91C1Ddb7c52b76c360a2F452777"
detected_at: "2026-12-08T11:15:38-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.61 (need >=0.82)"
margin_diff: -0.211
margin_diff_pct: -25.73
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 2.169
max_drawdown_pct: 0.0
chg_30m_pct: 2.169
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 0.146
hypothetical_outcome: "WIN"
smart_wallet_count: 55
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0285 Quant

Coin: [[Quant-4d062777]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.61 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +108% (need +50..+300), 1h +252% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.61 (need >=0.82)
- [[Rule F3]] PASS: liq $21,236 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 93/43=2.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.93 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 2.169%, max drawdown 0.0%, 30m change 2.169%, first touch neither, hypothetical exit F6_TIME 0.146% → WIN
