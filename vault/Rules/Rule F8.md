---
rule: "Rule F8"
linked: 93
failed: 12
tags: ["rule"]
---
# Rule F8

Entry gate F8 (added 2026-11-24 after SVAG #5): after a candidate passes everything, wait ~25s from the scout quote and re-quote; skip if price is > 5% below the scout price, liquidity is > 5% below the scout liquidity, or the fresh 5m change (F1) / 1h buys/sells (F4) now fail. Since 2026-11-24 (SEAL #7) the re-quote is a cache-busted fetch of the exact pair; if it is byte-identical to the scout (price + liquidity + txns) after one retry, or the fetch fails, F8 fails as stale.

[[Rules]]

Linked notes: 93 (12 failed or near-miss)

- [[R2-T6 Circel]] PASS
- [[R2-T7 SEAL]] PASS
- [[R2-T8 ROSTRUM]] PASS
- [[R2-T9 JESSE]] PASS
- [[R2-T10 BANK]] PASS
- [[R2-T11 SAOFOIL]] PASS
- [[R2-T12 SVAG]] PASS
- [[R2-T13 ABR]] PASS
- [[R2-T14 BULL]] PASS
- [[R2-T15 ABR]] PASS
- [[R2-T17 CookingCat]] PASS
- [[R2-T16 Baldwiper]] PASS
- [[R2-T18 Baldwiper]] PASS
- [[R2-T19 Warren]] PASS
- [[R2-T20 Warren]] PASS
- [[R2-T21 CookingCat]] PASS
- [[R2-T22 ACR]] PASS
- [[R2-T23 DTCCT]] PASS
- [[R2-T24 ANTS]] PASS
- [[R2-T25 ANTS]] PASS
- [[R2-T26 CAR]] PASS
- [[R2-T27 ACR]] PASS
- [[R2-T29 ACR]] PASS
- [[R2-T30 FAI]] PASS
- [[R2-T31 QI]] PASS
- [[R2-T28 XTX]] PASS
- [[R2-T32 HOPE]] PASS
- [[R2-T33 Blep]] PASS
- [[R2-T34 Pinu]] PASS
- [[R2-T35 CRYPTORESERVEAMERICA]] PASS
- [[R2-T36 UBF]] PASS
- [[R2-T37 ABR]] PASS
- [[R2-T38 ABR]] PASS
- [[R2-T39 ACR]] PASS
- [[R2-T40 ACR]] PASS
- [[R2-T41 DSUP]] PASS
- [[R2-T42 COOL]] PASS
- [[R2-T43 COOL]] PASS
- [[R2-T44 coin]] PASS
- [[R2-T46 DRB]] PASS
- [[R2-T47 Nupu]] PASS
- [[R2-T45 CHIPS]] PASS
- [[R2-T48 QA]] PASS
- [[R2-T49 BOX]] PASS
- [[R2-T50 BOX]] PASS
- [[R2-T51 ABR]] PASS
- [[R2-T52 NOF]] PASS
- [[R2-T53 NOF]] PASS
- [[R2-T54 coin]] PASS
- [[R2-T55 ABR]] PASS
- [[R2-T56 FLOW]] PASS
- [[R2-T57 CALYPSO]] PASS
- [[R2-T58 BEAT]] PASS
- [[R2-T59 ENERGY]] PASS
- [[R2-T60 ABR]] PASS
- [[R2-T61 AMM]] PASS
- [[R2-T62 ACR]] PASS
- [[R2-T63 Crocothy]] PASS
- [[R2-T64 SHIB]] PASS
- [[R2-T65 FUCKOFF]] PASS
- [[R2-T66 SVAG]] PASS
- [[R2-T67 SVAG]] PASS
- [[R2-T68 Opportunity]] PASS
- [[R2-T69 NEAR]] PASS
- [[R2-T70 CRANK]] PASS
- [[R2-T71 CRANK]] PASS
- [[R2-T72 ENERGY]] PASS
- [[R2-T73 PRED]] PASS
- [[R2-T74 CLANK]] PASS
- [[R2-T75 Popcat]] PASS
- [[R2-T76 Popcat]] PASS
- [[R2-T77 CLANK]] PASS
- [[R2-T78 Sorkincoin]] PASS
- [[R2-T79 CELEBRATE]] PASS
- [[R2-T80 RoboClaw]] PASS
- [[R2-T81 IQG]] PASS
- [[R2-T82 CLANK]] PASS
- [[R2-T83 CLANK]] PASS
- [[R2-T84 Torque]] PASS
- [[R2-T85 CLANK]] PASS
- [[R2-T86 O]] PASS
- [[NM-0054 SAOFOIL]] NEAR-MISS FAIL
- [[NM-0083 CookingCat]] NEAR-MISS FAIL
- [[NM-0121 ACR]] NEAR-MISS FAIL
- [[NM-0304 AU79]] NEAR-MISS FAIL
- [[NM-0342 AI]] NEAR-MISS FAIL
- [[NM-0373 DEBTDOG]] NEAR-MISS FAIL
- [[NM-0399 BOX]] NEAR-MISS FAIL
- [[NM-0457 ACR]] NEAR-MISS FAIL
- [[NM-0634 ORDILINK]] NEAR-MISS FAIL
- [[NM-1363 C]] NEAR-MISS FAIL
- [[NM-1492 GROK]] NEAR-MISS FAIL
- [[NM-1759 CLANK]] NEAR-MISS FAIL
