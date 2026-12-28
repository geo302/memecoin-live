---
trade: 91
run: 2
symbol: "BASEDUCK"
name: "Baseduck"
contract: "0xb200000000000000000000D6c5776fE7390F370D"
pair: "0x8f5044a04c9113019128050edf8da62d2d2868697b9eb898cbdb45f014b5637b"
result: "loss"
pnl_usd: -93.197324
pnl_pct: -40.079699
exit_type: "OTHER"
exit_reason: "Write-off: rug-liquidity-pulled - pool liquidity pulled on-chain, detected 2026-12-20 20:58:23 ET (LP provider 0x63935c75485d73a765dea30467c3e0bcb5492216); no verified sell quote after the pull; active liquidity 0 -> remaining 1,503,548 tokens booked at $0 [rio36-auto-writeoff, RIO-29 procedure] | TP1 leg: sold 50% at 9.308e-05 for $139.33 (P&L $+23.07); total trade P&L $-93.20"
entry_time: "2026-12-20T20:45:50-05:00"
exit_time: "2026-12-20T20:58:23-05:00"
entry_price: 7.7e-05
exit_price: 0.0
usd_in: 232.53
hold_time: "0h 12m 33s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 46507.48
peak_price: 0.000135
max_drawdown_pct: -5.390563
checks_source: "live entry checks"
check_F1: "PASS"
check_F2: "PASS"
check_F3: "PASS"
check_F4: "PASS"
check_F5: "PASS"
check_F7: "PASS"
check_F8: "PASS"
check_b: "PASS"
check_WP: "PASS"
f7_status: "PASS"
f7_reasons: []
smart_wallet_count: 17
smart_wallets: ["0x74b60a430f152a6a5a566396abdb9d45c64fcc34", "0xa5bb302214d1af70776031e12319dac00cc068c3", "0x15e8fd4368db493cc35d170807be817e13f7c2c9", "0x01acdc055e39962f26f6f362ac78ca979e99d555", "0x4b980788e7a95a917ff42119a9e7b256294f009e", "0xa630f85ff21fa0903072e476ba789e6a482688ee", "0x947c7b34216985434c98a77264a18dcef17e63e6", "0xa1fa3fe5652084354658da320bab57f187eb2042", "0x37629c7cd7b6665af15e7fb039bb873858a57d8a", "0x57096b0134474f274b0c316bc9359cf324f99c65", "0x0b2140168affffd67b284421318192de5580bae2", "0x64ea411d3ac4cdd560c28642ee3df82ae7a0655f", "0x4de5bf3204d589ec56f2e47b28881910cd281346", "0x87e120224c6261c7931970d24a7ae3191c1cc6b5", "0x52a7fd3e7bad2d7081ba3f3d8bd84e49863b6a9a", "0x971d45061d35af8123442727f9a54a58a7b0d698", "0x4e78879600189f57f5d5966289b750b4e8b34144"]
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: null
tags: ["trade", "run2", "loss", "exit/other"]
---
# R2-T91 BASEDUCK

Coin: [[BASEDUCK-b200370d]]  ·  Exit: [[Exit OTHER]]  ·  Run: [[Trades Run 2]]

**Result:** LOSS -40.08% ($-93.1973)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +162% (need +50..+300), 1h +623% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 1.26 (need >=0.82)
- [[Rule F3]] **PASS**: liq $46,507 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 100/43=2.33 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 7.678e-05->7.682e-05 (+0.1%, need -5%..+10%), liq $46,507->$46,521 (+0.0%, need >=-5%), 5m +162% (need +50..+300), buys/sells 102/43=2.37 (need >=2)
- [[Rule b]] **PASS**: score 14.91 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 17 → [[Smart Wallets]]

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## Why I entered
winner_pattern: 1h +623% 5m +162%, 1h buys/sells 100/43, vol1h/liq 1.26, score 14.91; smart wallets 17 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $232.53 (1% of $46,507 liq = $465.07, cap 5% eq $533.45, 95% cash $10,135.63; binding: 1% liq; x0.5 young pool <1h (age 5m) from $465.07); honeypot: not indexed (HTTP 404 pair not found) | GATE ALL PASS: F1 PASS 5m +162% (need +50..+300), 1h +623% (need <= +3500); F2 PASS vol1h/liq 1.26 (need >=0.82); F3 PASS liq $46,507 (need >=$20k); F4 PASS buys/sells 100/43=2.33 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]; F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 7.678e-05->7.682e-05 (+0.1%, need -5%..+10%), liq $46,507->$46,521 (+0.0%, need >=-5%), 5m +162% (need +50..+300), buys/sells 102/43=2.37 (need >=2)

## Exit
Write-off: rug-liquidity-pulled - pool liquidity pulled on-chain, detected 2026-12-20 20:58:23 ET (LP provider 0x63935c75485d73a765dea30467c3e0bcb5492216); no verified sell quote after the pull; active liquidity 0 -> remaining 1,503,548 tokens booked at $0 [rio36-auto-writeoff, RIO-29 procedure] | TP1 leg: sold 50% at 9.308e-05 for $139.33 (P&L $+23.07); total trade P&L $-93.20

## Mistake
Loss -40.1% ($-93.20): Write-off: rug-liquidity-pulled - pool liquidity pulled on-chain, detected 2026-12-20 20:58:23 ET (LP provider 0x63935c75485d73a765dea30467c3e0bcb5492216); no verified sell quote after the pull; active liquidity 0 -> remaining 1,503,548 tokens booked at $0 [rio36-auto-writeoff, RIO-29 procedure] | TP1 leg: sold 50% at 9.308e-05 for $139.33 (P&L $+23.07); total trade P&L $-93.20. gave back a +74.3% peak and closed at a loss. Entry facts: entry score 14.91, liq $46,507; 5m +162% / 1h +623%; vol1h/liq 1.26; 1h buys/sells 100/43; held 0h 12m 33s.

## Lesson
trail armed at +15% with an 8% width still lost money; consider a breakeven stop once +15% is reached.

Lesson topics: [[Lesson - Rugs and liquidity pulls]], [[Lesson - Trailing stops]], [[Lesson - Breakeven stop]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0x8f5044a04c9113019128050edf8da62d2d2868697b9eb898cbdb45f014b5637b
