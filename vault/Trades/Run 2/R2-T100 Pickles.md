---
trade: 100
run: 2
symbol: "Pickles"
name: "Pickles"
contract: "0x816f3463aCcA9cf9dE95842a3fC079D042f43741"
pair: "0x938e9949853b2ed1b78dc284f29c02da0863f821b73b515edb67e87db35d151b"
result: "loss"
pnl_usd: -77.427495
pnl_pct: -40.207454
exit_type: "OTHER"
exit_reason: "Write-off: rug-liquidity-pulled - pool liquidity pulled on-chain, detected 2026-12-21 21:29:43 ET (LP provider 0x99fee13270ed0b44f0c1d15f43060d385278729b); no verified sell quote after the pull; active liquidity 0 -> remaining 1,271,745 tokens booked at $0 [rio36-auto-writeoff, RIO-29 procedure] | TP1 leg: sold 50% at 9.112e-05 for $115.14 (P&L $+18.86); total trade P&L $-77.43"
entry_time: "2026-12-21T21:27:47-05:00"
exit_time: "2026-12-21T21:29:43-05:00"
entry_price: 7.6e-05
exit_price: 0.0
usd_in: 192.57
hold_time: "0h 01m 56s"
setup: "winner_pattern|pattern"
liquidity_at_entry: 38515.46
peak_price: 9.1e-05
max_drawdown_pct: -3.463223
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
smart_wallet_count: 41
smart_wallets: ["0x9d634a4521ea2f734522b23ba3f6a1c266d9dfd7", "0x8def5c158f95abb65f1594f3a7e4d7c4ed744475", "0xafca502bd4fe8c7fdd2a9a742c9aff5c5133c516", "0xe1912cd8a39850e59f3c6193794d3e4a5b30ffcf", "0xb2ce94fb0a058a886547f153810c89b6867b1d3b", "0x0a9e06daa1e3c35405f526a2af2fda60971f0a64", "0x11f1fdc1d6c09ea16832ea05c4048ad8102379d6", "0x4d2554659fa2ef60e084e7f0c0d6bc00fab01bb6", "0x5e42e67fa9701032471553624c9bdd62c6603e4a", "0x7ede547ecc261530d2544f4d0f11e553e4761f38", "0x8d054c62f000c5e72d685640e565d1438a305900", "0x7e18239d15157174b99c6d162e5ed6fb9d598761", "0x1879c8c65138b839b416738311ce298349922f7c", "0xedd6e782437d04a6fe365eb7c6e5cad4a4b1dec4", "0xda9f5ee6bfe7a59b0eebbecbde52496d2382b56c", "0x0622daf34b880c5c62438287900975a43262e813", "0x664132007901e7c6632a28dbd981acd16962d209", "0x26c07bcb213288f4229b097f8701a92d8f06ec8a", "0x6ea656ef48ccf08b3794890b7430584baa6778c2", "0x99c94e6c36a73103bc101802769b40e091e127ad", "0xc3ade44fdf0c04b8f1aec9554344d30ec2dbaf07", "0x2f460bf5567bb0bcc4aad312eb6bdcb07bfd88b5", "0x5f1dffa6b22f867a47a5d4d497abbce6ca29a362", "0x92604ea72ccf519a2201d4fef65690fd9fb459b6", "0x78b5f9439f1421c41219a92d785ddf8a2b9fd95e", "0x0feb75095c3ca3f7a184d491c74dbec362104db6", "0x09ba02f5c4cc1cb8f5f9d9f9ff480f22354c2ad2", "0x3ab4e13e8c0a5fe59b2ea240d9474ad3a2eaa1e0", "0x5763a1b6064f742944aabc9ae1d3d1979bbae16e", "0xe75779c07d70e3555a504ab738aa5af493536402", "0x0de3405b26e901a92db12ef199c3d3dce77377e4", "0x77ea7221ae62cd7d6be71b5ddaa7b7a5e175ae77", "0xeb53b9f8c674e8e25c8ef7b756d00e1106dbedd8", "0x538b9e703c1f2860aaed415efe4f603f4f5da935", "0x035e240eff265e1a628cd6262cef1aafefd1beeb", "0x297f5b9e8d15bdc1d7c3af24d6fa474873383bb7", "0x395a0dd760fa6ac3eab8dc24a4ac5d0a331e1fd8", "0x473a2fb7cd5ef3c6fd55cbc691f3e59cb206f5f8", "0x6daab8160f78899b93c493bb2a59fc5a837a8492", "0x1662b6a22b99605c469be9369a99b32921cfbeac", "0x671fa2307577a5bd739358fa18507f7684895a90"]
f7_gp_buy_tax_pct: null
f7_gp_sell_tax_pct: null
f7_top10_excl_lp_burn_pct: null
f7_lp_locked_or_burned_pct: null
f7_owner_renounced: false
f7_gp_is_honeypot: null
tags: ["trade", "run2", "loss", "exit/other"]
---
# R2-T100 Pickles

Coin: [[Pickles-816f3741]]  ·  Exit: [[Exit OTHER]]  ·  Run: [[Trades Run 2]]

**Result:** LOSS -40.21% ($-77.4275)  ·  setup `winner_pattern|pattern`

## Entry checks

- [[Rule F1]] **PASS**: 5m +167% (need +50..+300), 1h +850% (need <= +3500)
- [[Rule F2]] **PASS**: vol1h/liq 1.12 (need >=0.82)
- [[Rule F3]] **PASS**: liq $38,515 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] **PASS**: buys/sells 86/42=2.05 (need >=2)
- [[Rule F5]] **PASS**: fresh (no TP on ticker/address <6h)
- [[Rule F7]] **PASS**: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]
- [[Rule F8]] **PASS**: F8 PASS recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 7.073e-05->7.32e-05 (+3.5%, need -5%..+10%), liq $38,515->$39,318 (+2.1%, need >=-5%), 5m +176% (need +50..+300), buys/sells 88/42=2.10 (need >=2)
- [[Rule b]] **PASS**: score 14.22 (need >=12)
- [[Rule WP]] **PASS**: winner_pattern ok
- [[Rule F6]] exit rule (8 min / +10%)

**Smart wallets at entry (log only):** 41 → [[Smart Wallets]]

**F7 detail:** F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## Why I entered
winner_pattern: 1h +850% 5m +167%, 1h buys/sells 86/42, vol1h/liq 1.12, score 14.22; smart wallets 41 (log only, bot group excluded; bot-router wallets 0); pattern plan SL -7% TP1 +18% sell 50%, runner stop entry +2% / trail 15% from peak / hard TP +100%, breakeven +2% after +10%, F6 sell if no +10% in 8m (exit_e_v1); size $192.57 (1% of $38,515 liq = $385.15, cap 5% eq $530.53, 95% cash $10,080.07; binding: 1% liq; x0.5 young pool <1h (age 6m) from $385.15); honeypot: not indexed (HTTP 404 pair not found) | GATE ALL PASS: F1 PASS 5m +167% (need +50..+300), 1h +850% (need <= +3500); F2 PASS vol1h/liq 1.12 (need >=0.82); F3 PASS liq $38,515 (need >=$20k); F4 PASS buys/sells 86/42=2.05 (need >=2); F5 PASS fresh (no TP on ticker/address <6h); F6 PASS exit rule: +10% within 8m or sell; F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]; F8 PASS recheck 26s [fresh dexscreener pairs, cf MISS, try 1]: price 7.073e-05->7.32e-05 (+3.5%, need -5%..+10%), liq $38,515->$39,318 (+2.1%, need >=-5%), 5m +176% (need +50..+300), buys/sells 88/42=2.10 (need >=2)

## Exit
Write-off: rug-liquidity-pulled - pool liquidity pulled on-chain, detected 2026-12-21 21:29:43 ET (LP provider 0x99fee13270ed0b44f0c1d15f43060d385278729b); no verified sell quote after the pull; active liquidity 0 -> remaining 1,271,745 tokens booked at $0 [rio36-auto-writeoff, RIO-29 procedure] | TP1 leg: sold 50% at 9.112e-05 for $115.14 (P&L $+18.86); total trade P&L $-77.43

## Mistake
Loss -40.2% ($-77.43): Write-off: rug-liquidity-pulled - pool liquidity pulled on-chain, detected 2026-12-21 21:29:43 ET (LP provider 0x99fee13270ed0b44f0c1d15f43060d385278729b); no verified sell quote after the pull; active liquidity 0 -> remaining 1,271,745 tokens booked at $0 [rio36-auto-writeoff, RIO-29 procedure] | TP1 leg: sold 50% at 9.112e-05 for $115.14 (P&L $+18.86); total trade P&L $-77.43. gave back a +20.4% peak and closed at a loss. Entry facts: entry score 14.22, liq $38,515; 5m +167% / 1h +850%; vol1h/liq 1.12; 1h buys/sells 86/42; held 0h 01m 56s.

## Lesson
trail armed at +15% with an 8% width still lost money; consider a breakeven stop once +15% is reached.

Lesson topics: [[Lesson - Rugs and liquidity pulls]], [[Lesson - Trailing stops]], [[Lesson - Breakeven stop]], [[Lesson - Score and liquidity minimums]]

DexScreener: https://dexscreener.com/base/0x938e9949853b2ed1b78dc284f29c02da0863f821b73b515edb67e87db35d151b
