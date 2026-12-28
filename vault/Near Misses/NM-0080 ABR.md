---
near_miss: "NM-0080"
symbol: "ABR"
contract: "0xbe4bc2D04A767132dB67D4876e01cF2daf179074"
detected_at: "2026-12-01T07:25:02-05:00"
failed_check: "F7"
failed_detail: "F7 FAIL top-10 holders (excl. LP/pool/burn) 100.0% > 40% + NO_DATA (sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [top10 100.0%, hp n/r; not reported: sellability (no GoPlus honeypot field, honeypot.is unavailable), GoPlus taxes, is_mintable, transfer_pausable, is_blacklisted, owner_change_balance]"
margin_diff: null
margin_diff_pct: null
f7_status: "FAIL"
tracking_status: "done"
max_gain_pct: 261.461
max_drawdown_pct: -0.609
chg_30m_pct: 250.756
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 38.882
hypothetical_outcome: "WIN"
smart_wallet_count: 20
tags: ["near-miss", "failed/F7", "win"]
---
# Near miss NM-0080 ABR

Coin: [[ABR-be4b9074]]  ·  Failed only: [[Rule F7]]  ·  [[Near Misses]]

Never traded. Failed **F7**: F7 FAIL top-10 holders (excl. LP/pool/burn) 100.0% > 40% + NO_DATA (sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [top10 100.0%, hp n/r; not reported: sellability (no GoPlus honeypot field, honeypot.is unavailable), GoPlus taxes, is_mintable, transfer_pausable, is_blacklisted, owner_change_balance]

## All checks
- [[Rule F1]] PASS: 5m +56.15% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $31,824 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 59/29=2.03 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.94 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] FAIL: F7 FAIL top-10 holders (excl. LP/pool/burn) 100.0% > 40% + NO_DATA (sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [top10 100.0%, hp n/r; not reported: sellability (no GoPlus honeypot field, honeypot.is unavailable), GoPlus taxes, is_mintable, transfer_pausable, is_blacklisted, owner_change_balance]

## 30-minute tracking
status done, max gain 261.461%, max drawdown -0.609%, 30m change 250.756%, first touch TP, hypothetical exit TP 38.882% → WIN
