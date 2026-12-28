---
trade: 121
run: 2
symbol: "RUSHPAD"
name: "Rushpad"
contract: "0x6C2E66C02065203680554c4591Dd53506E1BEF40"
pair: "0x28accc6f58e4f0754e30c7b3a69db979aa295e3f266850e3fde35dbb5fef56d9"
result: "loss"
pnl_usd: -44.405954
pnl_pct: -41.369437
exit_type: "OTHER"
exit_reason: "Write-off: rug-liquidity-pulled - pool liquidity pulled on-chain, detected 2026-12-27 18:03:12 ET (LP provider 0x663a6412aaf23a8b7c7a64aacb1d171fb8dfa140); no verified sell quote after the pull; active liquidity 0 -> remaining 327,019 tokens booked at $0 [rio36-auto-writeoff, RIO-29 procedure] | TP1 leg: sold 50% at 0.000195 for $62.93 (P&L $+9.26); total trade P&L $-44.41"
entry_time: "2026-12-27T18:02:32-05:00"
exit_time: "2026-12-27T18:03:12-05:00"
entry_price: 0.000164
exit_price: 0.0
usd_in: 107.34
hold_time: "0h 00m 40s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 42936.45
peak_price: 0.000223
max_drawdown_pct: -8.045305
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
smart_wallet_count: 11
smart_wallets: ["0xc2db3150e04a576a25c443baa7e94f870cb752ee", "0xd999ee8bef64eda7cb956c1cdf141348dde4de2b", "0x41c728f35b72630d62a36d34ae99ecb71509beb9", "0x42b10dc7ce1e734100e7f279171fed29b159b7de", "0x5e4326ad17c626350490cf391c715d9ab0f54ce4", "0xe88fafdb53668380ac81bc9926798553dc28943d", "0x17b448dff654c5c20a2289da8a6ae30eda665b1d", "0x20f946c31d735e84ea816c6d5a5e295113681688", "0xb544d4753aa6ef88ab9fa1465874f36f9dc10a03", "0x8e80e2c85158baa671544068d5d743c62806083c", "0xf403955c18061427207bc7e600a67176593f9235"]
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: null
tags: ["trade", "run2", "loss", "exit/other"]
---
# R2-T121 RUSHPAD

Coin: [[RUSHPAD-6c2eef40]]  ·  Exit: [[Exit OTHER]]  ·  Run: [[Trades Run 2]]

**Result:** LOSS -41.37% ($-44.4060)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +224% (need +50..+300), 1h +224% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] **PASS**: liq $42,936 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 109/54=2.02 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 0.0001931->0.0002034 (+5.3%, need -5%..+10%), liq $42,936->$44,065 (+2.6%, need >=-5%), 5m +241% (need +50..+300), buys/sells 135/67=2.01 (need >=2)
- [[Rule b]] **PASS**: score 13.97 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 11 → [[Smart Wallets]]

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## Why I entered
winner_pattern: 1h +224% 5m +224%, 1h buys/sells 109/54, vol1h/liq 0.93, score 13.97; smart wallets 11 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $214.68 (1% of $42,936 liq = $429.36, cap 5% eq $530.80, 95% cash $10,085.27; binding: 1% liq; x0.5 young pool <1h (age 2m) from $429.36); honeypot: not indexed (HTTP 404 pair not found) | GATE ALL PASS: F1 PASS 5m +224% (need +50..+300), 1h +224% (need <= +3500); F2 PASS vol1h/liq 0.93 (need >=0.82); F3 PASS liq $42,936 (need >=$20k); F4 PASS buys/sells 109/54=2.02 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]; F8 PASS recheck 25s [fresh dexscreener pairs, cf MISS, try 1]: price 0.0001931->0.0002034 (+5.3%, need -5%..+10%), liq $42,936->$44,065 (+2.6%, need >=-5%), 5m +241% (need +50..+300), buys/sells 135/67=2.01 (need >=2)

## Exit
Write-off: rug-liquidity-pulled - pool liquidity pulled on-chain, detected 2026-12-27 18:03:12 ET (LP provider 0x663a6412aaf23a8b7c7a64aacb1d171fb8dfa140); no verified sell quote after the pull; active liquidity 0 -> remaining 327,019 tokens booked at $0 [rio36-auto-writeoff, RIO-29 procedure] | TP1 leg: sold 50% at 0.000195 for $62.93 (P&L $+9.26); total trade P&L $-44.41

## Mistake
Loss -41.4% ($-44.41): Write-off: rug-liquidity-pulled - pool liquidity pulled on-chain, detected 2026-12-27 18:03:12 ET (LP provider 0x663a6412aaf23a8b7c7a64aacb1d171fb8dfa140); no verified sell quote after the pull; active liquidity 0 -> remaining 327,019 tokens booked at $0 [rio36-auto-writeoff, RIO-29 procedure] | TP1 leg: sold 50% at 0.000195 for $62.93 (P&L $+9.26); total trade P&L $-44.41. gave back a +36.1% peak and closed at a loss. Entry facts: entry score 13.97, liq $42,936; 5m +224% / 1h +224%; vol1h/liq 0.93; 1h buys/sells 109/54; held 0h 00m 40s.

## Lesson
trail armed at +15% with an 8% width still lost money; consider a breakeven stop once +15% is reached. Review: LP pulled within about 40s of entry; TP1 had already banked part of the position and the rest booked at $0. A trail or breakeven stop cannot protect against an LP pull, so the trail note above does not apply. No rule change.

Lesson topics: [[Lesson - Rugs and liquidity pulls]], [[Lesson - Trailing stops]], [[Lesson - Breakeven stop]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0x28accc6f58e4f0754e30c7b3a69db979aa295e3f266850e3fde35dbb5fef56d9
