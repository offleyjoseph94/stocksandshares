# Watchlist Changelog

Newest entry at the top. Each entry covers one weekly research cycle.

---

## 2026-12-28 — Weekly research refresh (limited-scope run)

- **Scope caveat**: web search this run returned patchy, partly undated results. Only figures backed by a dated source were changed; everything else is unchanged from 2026-12-21 and should be verified live.
- **Market**: Dec 24 (shortened session) S&P 500 closed ~7,431 (+0.7%), Nasdaq ~25,190, Dow ~50,540; week S&P +1.8%. Driver cited: six-month extension of the US-China trade truce plus megacap strength.
- **MU $800 → ~$760**: Dec 24 close (-1.4% on the day, single source). Note updated; still flagged as needing live verification.
- **AVGO**: one undated source suggests ~$398 (vs $351 in the dashboard). Not applied: date unclear. Check live.
- **Income (DIV)**: BATS ex-dividend date (Dec 24) has passed; removed the "URGENT" flag. Dividend-cut scan: FMC suspended its dividend (Dec 17/21), PennyMac Mortgage Trust cut 25% to $0.30, Redwood Trust cut to $0.02, Ambev's distribution fell ~43%. None are on the DIV list, so no changes needed.
- **IPOs / ETFs / universe**: no changes; no names added or removed.
- Validated: `stockData` and `ipoData` parse as JSON; `DIV` (18) and `ETF` (12) parse as JavaScript.

## 2026-12-21 — Weekly research refresh (limited-scope run)

- **Scope caveat**: web research this run was patchy (several sites unreachable, secondary sources conflicting). Only figures I could support were changed; all other prices/yields are unchanged from 2026-12-14 and should be verified live.
- **NVDA $127 → ~$138**: Dec 17 close $137.77 (+11.8%, best day since Huang's return) on reports of an Anthropic deal and a softer US stance on China; still ~42% below the Oct 6 record ($239). Congressional/DOJ probes unresolved. SMH ETF note updated.
- **MU price set to ~$800 (was null)**: Q1 FY2027 reported Dec 17 — record results, ~$68B guide, $36B buyback added, but shares fell after hours on flat margin guidance. Sources conflict on revenue scale versus the earlier entry, so flagged UNVERIFIED.
- **Broad AI rally Dec 17** (AMD, AVGO, MRVL, CRWV reported up); S&P 500 ~7,197, Nasdaq ~24,420. Exact prices for these not confirmed, so left unchanged.
- **Income (DIV)**: BATS ex-dividend Dec 24 is now 3 days away. **Fixed a missing comma between the Shell and AbbVie entries that left the `DIV` array as invalid JavaScript** (income section would not have rendered). Searched for dividend cuts: Douglas Emmett and Campbell's cut payouts, but neither is on the list; no cuts found among tracked names.
- **IPOs**: no changes — December US calendar reported empty; no confirmed new pricing dates found.
- No names added or removed; all six genres already at 9–16 names.

## 2026-12-14 — Weekly research refresh

### Macro context
- **NVDA Congressional investigation + DOJ antitrust probe**: Congressional investigation escalated Dec 8-10; DOJ antitrust probe confirmed; UBS cut PT $220→$170; material weakness disclosure in financials. NVDA fell from ~$148 to ~$127 (−14%).
- **AVGO Q4 FY2026 BEAT (Dec 9)**: Broadcom delivered record Q4 — revenue $35.4B +97% YoY, AI segment $22.3B +245% YoY; FY2027 AI revenue guide $125B (vs $115B prior). Dividend declared, ex-div Dec 21.
- **GEV −13% (Redburn Atlantic cut)**: Redburn cut GE Vernova to Neutral with $590 PT citing AI power demand risk; outlier vs $1,127 consensus. Fell from $785 to $685.
- **BE −8% (SpaceX deal not confirmed)**: Bloomberg clarified the 4.3GW SpaceX filing was a permit application, not a signed contract. BE risk upgraded to aggressive; fell $192→$176.
- **VST/CEG +11% recovery**: Vistra new 15-year Diamondback Energy West Texas AI data-centre PPA announced; VST ex-div Dec 22. Constellation recovery broadly in line. VST $129→$143, CEG $248→$275.
- **ASTS −14% (Firefly dilution)**: AST SpaceMobile issued 10M new shares for Firefly acquisition; short-term dilution headwind. Offset partly by $100M Space Force SB-AMTI contract. ASTS $28→$24.
- **OKLO −14% (Atomic Alchemy acquisition)**: Oklo acquired Atomic Alchemy nuclear isotope subsidiary; market read it as capital deployment away from core Aurora SMR. OKLO $21→$18.
- **CRCL/COIN recovery (+14-18%)**: Bitcoin stabilised at $47-48K following Dec 5-6 quantum-security FUD processing. CRCL $44→$51, COIN $91→$105.
- **IONQ Canaccord NEW Buy PT $50**: Canaccord Genuity initiated IonQ with Buy and $50 PT, reinforcing Dec 7 Jefferies $80 PT. IONQ $31→$29 slight pull-back.
- **BATS ex-dividend Dec 24 (10 days away)**: British American Tobacco 61.26p/share quarterly dividend — income buyers must hold shares by 24 December 2026. URGENT flag added.
- **O (Realty Income) monthly payment Dec 15**: Monthly dividend payment due Dec 15 2026 for holders of record.

### New additions
- **MU (Micron Technology)** added to AI & Compute: HBM4 AI memory play; Q4 FY2026 record $8.7B revenue; primary supplier for NVDA HBM3e/HBM4; Canaccord PT $225, Piper Sandler PT $200. Price set null — verify live.
- **SQ (Block Inc)** added to Fintech & Other: Square + Cash App + Bitcoin treasury; Q3 2026 gross profit +18% YoY; Mizuho Buy PT $120; pivoting into AI with AI-first point-of-sale. Price set null — verify live.

### Price changes
| Ticker | Prev | Now | Change | Key driver |
|--------|------|-----|--------|-----------|
| NVDA | $148 | $127 | −14% | Congressional investigation, DOJ probe, material weakness |
| AVGO | $345 | $351 | +2% | Q4 FY2026 BEAT; AI rev $22.3B +245% YoY |
| GEV | $785 | $685 | −13% | Redburn cut to Neutral/$590 |
| OKLO | $21 | $18 | −14% | Atomic Alchemy acquisition |
| CEG | $248 | $275 | +11% | Recovery; power sector stabilisation |
| VST | $129 | $143 | +11% | Diamondback 15-yr West Texas PPA; ex-div Dec 22 |
| FSLR | $150 | $145 | −3% | Near 52-wk lows; MIP live but no rally |
| ENPH | $22 | $20 | −9% | At 52-wk lows |
| BE | $192 | $176 | −8% | SpaceX deal clarified as permit not signed contract |
| PLTR | $178 | $181 | +2% | Steady |
| RKLB | $57 | $55 | −4% | Slight pull-back; Mizuho overhead |
| ASTS | $28 | $24 | −14% | Firefly dilution; $100M Space Force contract |
| IONQ | $31 | $29 | −6% | Slight pull-back despite Canaccord Buy PT $50 |
| CRCL | $44 | $51 | +16% | BTC stabilising; recovering from quantum-FUD low |
| COIN | $91 | $105 | +15% | BTC stabilising; recovering from quantum-FUD low |
| HOOD | $70 | $72 | +3% | Slight recovery with crypto stabilisation |
| BTC | $47,000 | $48,000 | +2% | Stabilising at $47-48K post quantum-FUD |

### ETF moves
| Ticker | Prev | Now | Change | Note |
|--------|------|-----|--------|------|
| SMH | $500 | $490 | −2% | NVDA drag offset by AVGO lift |
| BOTZ | $33 | $33 | flat | PLTR $181, RKLB $55, ASTS $24 |
| URA | $34 | $31 | −9% | OKLO Atomic Alchemy acquisition |
| NLR | $100 | $103 | +3% | VST/CEG recovery; GEV fell |
| ICLN | $16 | $15 | −6% | Clean energy weak; BE SpaceX clarification |
| LIT | $61 | $59 | −3% | Lithium weak |
| ITA | $206 | $208 | +1% | Slight stabilisation |
| UFO | $34 | $32 | −6% | RKLB/ASTS down |
| QTUM | $142 | $135 | −5% | Quantum cooling from Dec 1-7 surge; Canaccord note mixed |
| FINX | $24 | $26 | +8% | CRCL/COIN recovery; SQ added this week |
| XBI | $150 | $150 | flat | No major catalysts |
| IBB | $212 | $212 | flat | No major catalysts |

---

## 2026-12-07 — Weekly research refresh

### Macro context
- **NSA post-quantum cryptography advisory (Dec 5)**: CISA/NSA issued joint guidance on post-quantum migration timelines — triggered a quantum sector surge of +25-38% weekly. IONQ +29%, RGTI +14%, QBTS +13%, INFQ +8%, QNT +9%.
- **Crypto quantum-security scare (Dec 5-6)**: The NSA advisory sparked FUD that quantum computers could break Bitcoin's encryption. BTC fell from ~$63K to ~$41K in 48 hours before recovering to ~$47K by Dec 7. CRCL (Circle) fell 47% ($83→$44); COIN fell 27% ($125→$91). OpenAI and Anthropic issued public rebuttals Dec 6, debunking the quantum threat to current blockchain security.
- **IONQ India C-DAC MOU (Dec 3)**: IonQ signed a memorandum of understanding with India's Centre for Development of Advanced Computing — strategic international quantum partnership.
- **Infleqtion at NVIDIA Accelerated Quantum Research Center**: Major validation; Infleqtion's neutral-atom hardware installed at the NVIDIA quantum research facility.
- **Section 232 MIP LIVE (Dec 4)**: Minimum import prices on crystalline-silicon solar products went into effect. No immediate rally in solar names (FSLR $150, SEDG $21 remain near 52-wk lows) — structural tailwind not yet priced in.
- **Bernstein STARTED Underperform on FSLR**: Despite the MIP tailwind, Bernstein initiated with Underperform; sector headwinds outweighing the catalyst near-term.
- **OKLO Aurora SMR delay**: Aurora commercial operation delayed ~1 year beyond prior target; BofA cut PT $80→$40, UBS cut $41→$26.
- **ITA defence sector -~10% weekly**: Sector rotation away from defence dragged AVAV ($185→$170), KTOS ($60→$55).
- **PLTR +27% recovery**: Palantir rallied strongly from $140 to $178 — S&P 500 positioning and Q3 beat fundamentals supporting.
- **AVGO Dec 9 earnings imminent**: Broadcom at $345 heading into the Dec 9 FY2026 Q4 earnings; AI revenue FY2027 ~$115B intact.
- **BloomEnergy SpaceX 4.3GW fuel-cell filing** (Bloomberg Dec 1): SpaceX filed to procure 4.3GW of Bloom fuel cells for data-centre power — partial catalyst offsetting class-action pressure on BE ($258→$192).
- **Mizuho STARTED Underperform on RKLB** ($40 PT): Counterbalanced by continued operational momentum (101st Electron Nov 27; backlog $3.57B record); RKLB continued to $57.
- **Barclays Buy PT $55 on ASTS** (Dec 3 upgrade).
- **BATS ex-dividend IMMINENT (December 24, 2026)**: 61.26p/share quarterly dividend — income buyers must hold by Dec 24.
- **Lightmatter added to IPO pipeline**: ~$4.4B private valuation; AI photonic interconnect backed by Google, Nvidia and Cisco; targeting 2027 IPO.

### Crypto updates
| Ticker | Prev | Now | Change | Note |
|--------|------|-----|--------|------|
| BTC | $63,500 | $47,000 | −26% | Quantum-security scare Dec 5-6 → fell to $41K; recovered $47K by Dec 7 |
| ETH | $1,915 | $1,480 | −23% | Fell with BTC in quantum-security scare |
| XRP | $1.10 | $0.78 | −29% | Fell sharply in quantum-security scare |

### Price updates (verify live before trading)
| Ticker | Prev | Now | Change | Note |
|--------|------|-----|--------|------|
| NVDA | $150 | $148 | −1% | Congressional testimony positive; fundamentals intact |
| AVGO | $312 | $345 | +11% | Dec 9 FY2026 Q4 earnings IMMINENT; AI revenue FY2027 ~$115B intact |
| TSM | $378 | $360 | −5% | Slight pullback; Q4 guidance $52.3-54.3B record |
| AMD | $425 | $451 | +6% | Recovery from Nov lows; MI400 racks shipping |
| ANET | $194 | $201 | +4% | Q3 $3.66B +58.5% YoY; Q4 guidance $3.9-4.0B |
| VRT | $175 | $180 | +3% | AI capex tailwind |
| GEV | $735 | $785 | +7% | AI capex tailwind confirmed; Argus Buy PT $1,100 |
| CEG | $268 | $248 | −7% | Fell 5.9% Dec 4; merchant power macro |
| VST | $115 | $129 | +12% | Sharp recovery from lows; FY2027 guidance intact |
| CCJ | $73 | $67 | −8% | Testing 52-wk low territory; 5th consecutive quarterly miss |
| OKLO | $23.55 | $21 | −11% | Aurora SMR ~1yr delay; BofA $80→$40, UBS $41→$26 |
| FSLR | $152 | $150 | −1% | MIP LIVE Dec 4; Bernstein Underperform started; near 52-wk low |
| SEDG | $22 | $21 | −5% | MIP LIVE but no rally; near 52-wk low |
| BE | $258 | $192 | −26% | SpaceX 4.3GW fuel-cell filing; class-action ongoing |
| SPCX | $147 | $132 | −10% | Dipped from prior |
| PLTR | $140 | $178 | +27% | Strong recovery; S&P 500 positioning; Q3 $2.31B +96% YoY |
| RKLB | $50 | $57 | +14% | Continued momentum; Mizuho Underperform started ($40 PT) |
| ASTS | $26 | $28 | +8% | Barclays Buy PT $55 upgraded Dec 3 |
| KTOS | $60 | $55 | −8% | ITA sector pressure |
| AVAV | $185 | $170 | −8% | ITA sector pressure |
| IONQ | $24 | $31 | +29% | C-DAC India MOU Dec 3; NSA advisory Dec 5; Jefferies $80 |
| RGTI | $7 | $8 | +14% | NSA quantum advisory surge |
| QBTS | $7.5 | $8.5 | +13% | NSA quantum advisory surge; H1 bookings $36M vs $3M prior year |
| QNT | $34 | $37 | +9% | Recovery; bookings $81M YTD |
| QUBT | $7.25 | $7.75 | +7% | Sector momentum |
| INFQ | $9.75 | $10.50 | +8% | Installed at NVIDIA Accelerated Quantum Research Center |
| CRCL | $83 | $44 | −47% | SHARP — Dec 5-6 quantum-security scare; Circle USDC franchise intact |
| COIN | $125 | $91 | −27% | Quantum-security scare; crypto panic; partial recovery |
| HOOD | $75 | $70 | −7% | Crypto weakness |
| KLAR | $19 | $14 | −26% | Eased from recent high |
| SOFI | $13.37 | $13 | −3% | Steady |
| NTRA | $288 | $306 | +6% | Recovery from Q3 miss; Signatera Japan PMDA approval intact |
| RXRX | $3.05 | $3.20 | +5% | Steady |
| AFRM | $73 | $70 | −4% | Slight pullback |

### ETF price updates
| ETF | Prev | Now | Key notes |
|-----|------|-----|-----------|
| SMH | $480 | $500 | AVGO $345 earnings imminent; AMD $451 recovery |
| BOTZ | $33 | $33 | PLTR +27%; RKLB $57 operational momentum |
| URA | $33 | $34 | CCJ $67 52-wk low; OKLO $21 Aurora delay |
| NLR | $100 | $100 | CEG $248 −7%; GEV $785 +7%; VST $129 recovery |
| ICLN | $18 | $16 | MIP LIVE Dec 4; no immediate rally; FSLR/SEDG near lows |
| LIT | $76 | $61 | Sharp pullback; EV demand + lithium price cycle weakness |
| ITA | $230 | $206 | Sector -10% weekly; PLTR $178 +27% buffers the basket |
| UFO | $34 | $34 | RKLB $57; ASTS $28; SPCX $132 |
| QTUM | $105 | $142 | MAJOR: NSA advisory Dec 5 — quantum sector +25-38% weekly |
| FINX | $22 | $24 | CRCL $44 (−47%); COIN $91 (−27%); quantum-security scare |
| XBI | $153 | $150 | NTRA $306 recovery; RXRX $3.20 steady |
| IBB | $210 | $212 | Broadly stable; large-cap biopharma defensive |

### Dividend / income updates
| Ticker | Prev yield | Now yield | Note |
|--------|-----------|-----------|------|
| T | ~4.5% | ~5.0% | Stock dipped; payout flat since 2022 restructure |
| MO | ~6.4% | ~5.8% | Stock ~$77; $4.44/yr annualised |
| XOM | ~2.3% | ~2.6% | Stock ~$157 (pulled back from $177 Oct high) |
| JNJ | ~3% | ~2.2% | Stock higher as valuation re-rates |
| ABBV | ~3.3% | ~2.4% | Stock significantly appreciated on Skyrizi/Rinvoq execution |
| ENB | ~5.4% | ~5.7% | Stock dipped modestly |
| LGEN | ~7.0% | ~7.5% | Share price dipped; H2 dividend paid |
| BATS | ~5.8% | ~5.5% | IMMINENT: ex-div December 24, 2026 (61.26p/share) |
| AV. | ~5.5% | ~6.1% | Share price dipped since Oct 15 payout |
| NG. | ~5.5% | ~4.0% | Share price appreciated substantially; ex-div Nov 19 passed |
| IMB | ~6% | ~5.75% | Stock higher; FY2026 dividend 166.72p +4% YoY confirmed |
| SHEL | ~4.3% | ~3.2% | Share price appreciated markedly |

### IPO pipeline changes
- **Lightmatter ADDED**: ~$4.4B, AI photonic interconnect (Passage interconnect chip; Envise processor), backed by Google, Nvidia, Cisco. Targeting 2027 IPO. No S-1 filed yet.

---

## 2026-11-30 — Weekly research refresh

### Macro context
- **LEADERSHIP RESOLVED — Jensen Huang REINSTATED as NVDA CEO** (Nov 23): Unanimous board vote reinstated Huang as CEO/President/Director, only 11 days after his resignation. Stock surged 31% (best day since May 2003) on reinstatement, settled ~$150. Board investigation into his conduct remains open — watch for findings.
- **Chip index -14.1% for November** — third-worst month for the semiconductor index since 1999. NVDA -26.5%, MRVL -28.4%, AMD -15.9%; AVGO -4.2% (most resilient).
- **Post-election power sector selloff continues**: VST, CEG, GEV all remain under pressure after the Nov 4 Democratic sweep; VST hardest hit (-27% from $158 to $115).
- **Dec 4 Section 232 MIP NOW 4 DAYS AWAY**: FSLR and SEDG remain at or near 52-week lows DESPITE the imminent catalyst. This is the week the minimum import prices on crystalline-silicon solar materials land.
- **RKLB 101st Electron launch SUCCESS** (Nov 27): Rocket Lab executed its 101st Electron launch, triggering a ~39% weekly rally from $36 to ~$50.
- **Quantum sector sustained selloff**: QNT fell from $52 to ~$34 (-35%) as broad quantum sector pressure from IONQ dilution/pivot and RGTI miss continued through November.
- **COIN all-time low**: Coinbase hit $119.84 all-time low on Nov 16; partial recovery to ~$125 by Nov 30.
- **KlarnaUSD stablecoin launched** (Nov 25): Klarna launched its own USD stablecoin for zero-fee instant transfers between Klarna accounts.
- **Figure AI**: $39B private valuation (Nvidia-backed humanoid robots); added to IPO watch.

### Price updates (verify live before trading)
| Ticker | Prev | Now | Change | Note |
|--------|------|-----|--------|------|
| NVDA | $155 | $150 | −3% | Jensen Huang REINSTATED CEO Nov 23 — leadership crisis resolved; stock surged 31% from ~$125 lows then settled |
| AVGO | $305 | $312 | +2% | Most resilient major chip (-4.2% for Nov); Dec 9 earnings IMMINENT |
| AMD | $490 | $425 | −13% | Semis selloff; MI400 shipping intact |
| GEV | $760 | $735 | −3% | Post-election power sector pressure continues; Huang reinstatement partial positive |
| CEG | $285 | $268 | −6% | Post-election merchant power pressure continues |
| VST | $158 | $115 | −27% | SHARP DECLINE — hardest-hit merchant-power name post-Nov 4 election |
| VRT | $175 | $175 | flat | Huang reinstatement removes AI capex uncertainty overhang |
| RKLB | $36 | $50 | +39% | SHARP RISE — 101st Electron launch SUCCESS Nov 27; +39% weekly move |
| QNT | $52 | $34 | −35% | SHARP DROP — quantum sector sustained pressure |
| COIN | $155 | $125 | −19% | Hit all-time low $119.84 Nov 16; partial recovery |
| SOFI | $16 | $13.37 | −16% | Continued fintech/crypto sector weakness; Q3 fundamentals intact |
| NTRA | $318 | $288 | −9% | Q3 2026 missed revenue estimates |
| CRCL | $52 | $83 | +60% | RECOVERED from depressed levels; USDC fundamentals intact; ARK buying confirmed |
| KLAR | $21 | $19 | −10% | Fintech sector weakness; KlarnaUSD stablecoin launched Nov 25 |
| FSLR | $152 | $152 | flat | Dec 4 MIP NOW 4 DAYS AWAY (was 11 days) — urgency note updated |
| SEDG | $22 | $22 | flat | Dec 4 MIP NOW 4 DAYS AWAY (was 11 days) — urgency note updated |

### New entries
- **Figure AI** added to ipoData pipeline — $39B private valuation (Nov 2026), Nvidia-backed humanoid robotics company; Figure 02 commercially deployed in BMW manufacturing; ~2027 IPO candidate.
- **Shell plc (SHEL)** added to DIV section — FTSE 100 oil major, LSE-listed ~4.3% yield, no UK withholding tax, steady dividend growth post-2020 restoration, $3.5B/quarter buyback.

### Key events
- **Jensen Huang reinstated** (Nov 23): unanimous NVDA board vote reinstated him as CEO, President, Director — 11 days after resignation. 31% single-day surge, best since May 2003.
- **GTC Washington conference** opened Nov 30 — first public event under reinstated Huang.
- **AVGO Dec 9 earnings**: Q4 FY2026 results — the most important chip name catalyst of the week.
- **Dec 4 Section 232 MIP**: minimum import prices on crystalline-silicon solar materials effective Dec 4; FSLR (zero-polysilicon CdTe) and SEDG (domestic inverter) are the primary beneficiaries.
- **RKLB 101st Electron** (Nov 27): operational milestone confirmed; +39% weekly rally.
- **KlarnaUSD stablecoin** (Nov 25): instant zero-fee USD transfers between Klarna accounts.

### Income / DIV section
- **IMB 3rd interim ex-dividend ~Nov 26-27 HAS PASSED** — holders of record as of that date will receive the payment; next ex-div is 4th interim ~Mar 2027.
- **O (Realty Income)**: ex-dividend Nov 30 — TODAY is the last trading day for income buyers ahead of this month's payment.
- **Shell (SHEL) ADDED**: FTSE 100 oil major, LSE-listed, ~4.3% yield, no UK withholding tax.

---

## 2026-11-23 — Weekly research refresh

### Macro context
- **NVDA CEO resignation** (Nov 18): Jensen Huang resigned citing personal reasons; Colette Kress (CFO) named interim CEO. Despite Q3 FY2027 BEAT ($115.8B revenue +103% YoY, EPS $2.68 vs $2.47 est, Q4 guided $130B), shares fell on the leadership shock.
- **Anthropic (ANT) LISTED** Nov 19 on NASDAQ at $97/share — the biggest tech IPO of 2026. ANT added to watchlist; removed from ipoData pipeline.
- **Clean energy sector selloff**: FSLR fell to near 52-week lows ($150.98 on Nov 18) and SEDG/ENPH also hit lows — DESPITE the Dec 4 Section 232 MIP being only 11 days away.
- **ANET massive Q3 beat** (Nov 14): revenue $3.66B +58.5% YoY, Q4 guided $3.9-4.0B; stock jumped significantly.
- **Coinbase federal trust bank charter** approved in principle — COIN boosted to $155.
- **IMB full-year results** (Nov 17): total FY2026 dividend 166.72p +4.0%; sixth consecutive year of growth; 3rd interim ex-div ~Nov 26-27; £1.5B FY2027 buyback launched.
- **NG. ex-dividend Nov 19 HAS PASSED** — payment Jan 12 2027 to holders of record.

### Price updates (verify live before trading)
| Ticker | Prev | Now | Change | Note |
|--------|------|-----|--------|------|
| NVDA | $169 | $155 | −8% | CEO resignation (Jensen Huang → Colette Kress interim); Q3 BEAT $115.8B +103% YoY |
| AVGO | $299 | $305 | +2% | Partial chip recovery; Dec 9 earnings in focus |
| AMD | $458 | $490 | +7% | NVDA CEO rotation; MI400 demand intact |
| VRT | $183 | $175 | −4% | AI capex concern from leadership change |
| GEV | $815 | $760 | −7% | AI power capex uncertainty from NVDA CEO change |
| ANET | $170 | $186 | +9% | Q3 MASSIVE BEAT: $3.66B +58.5% YoY; Q4 guided $3.9-4.0B |
| TSM | $380 | $378 | −1% | Slight pullback; fundamentals intact |
| ARM | $215 | $220 | +2% | Minor recovery |
| FSLR | $206 | $152 | −26% | NEAR 52-WEEK LOWS — sector selloff despite Dec 4 MIP only 11 days away |
| ENPH | $33 | $22 | −33% | NEAR 52-WEEK LOWS — Section 25D secure but macro/sector pressure |
| NXT | $98 | $91 | −7% | Sector-wide clean energy pullback |
| SEDG | $28 | $22 | −21% | NEAR 52-WEEK LOWS — Dec 4 MIP only 11 days away; Q4 guidance soft |
| IONQ | $29 | $24 | −17% | Lock-up expiry Nov 14 settled; found support; next earnings |
| RGTI | $8 | $7 | −13% | Ongoing weakness; pre-revenue moonshot |
| QBTS | $8 | $7.5 | −6% | Sector pressure; early-stage |
| CRCL | $87 | $52 | −40% | SHARP DROP below listing price; ARK buying; USDC fundamentals intact |
| COIN | $136 | $155 | +14% | Federal trust bank charter boost; crypto recovery |
| HOOD | $80 | $75 | −6% | Q3 crypto revenue −55%; prediction markets +6x |
| RKLB | $40 | $36 | −10% | Sector selloff; Neutron development ongoing |
| PLTR | $162 | $140 | −14% | Risk-off rotation after strong YTD run |
| ANT | — | $97 | NEW | Anthropic LISTED Nov 19 2026 at $97 on NASDAQ |

### New entries
- **ANT (Anthropic)** added to AI & Compute — NASDAQ listing Nov 19 2026 at $97; $4B ARR; world's #2 AI lab.

### Removed from ipoData pipeline
- **Anthropic** — now listed as ANT on NASDAQ at $97.

### Key events
- **NVDA Q3 FY2027 BEAT** (Nov 17): revenue $115.8B +103% YoY, EPS $2.68 vs $2.47 est; Q4 guided $130B; gross margin guided 71-72%. CEO Jensen Huang resigned same day.
- **ANT IPO** (Nov 19): Anthropic listed on NASDAQ at $97, 6x oversubscribed. Largest AI/tech IPO of 2026.
- **ANET Q3 BEAT** (Nov 14): revenue $3.66B +58.5% YoY; Q4 guided $3.9-4.0B.
- **Dec 4 Section 232 MIP** — now only 11 days away; FSLR and SEDG at or near 52-week lows despite the imminent catalyst.

### Income / DIV section
- **NG. ex-dividend Nov 19 HAS PASSED** — payment Jan 12 2027; remove urgency note.
- **IMB FY2026 results** (Nov 17): total FY2026 dividend 166.72p +4.0%; sixth consecutive year of growth; 3rd interim ex-div ~Nov 26-27; £1.5B FY2027 buyback launched.
- **O (Realty Income)**: yield updated to ~5.5%; next ex-div Nov 30 approaching.

---

## 2026-11-16 — Weekly research refresh

### Macro context
- **Hot Oct CPI** (Nov 12): +0.4% MoM vs +0.3% expected; keeps Fed on hold at 3.75-4%. NVDA fell to new low $168.89 on the print.
- **NVDA Q3 FY2027 earnings TOMORROW Nov 17** — consensus $108.8B revenue / $2.47 EPS. Single biggest macro event of the week.
- **Anthropic (ANT) IPO pricing TOMORROW Nov 18, first trading NOV 19** — 6x oversubscribed; price range $70-$78/share; at $78 ≈ $1.4T valuation. Biggest tech IPO of 2026.
- **Semiconductor sector partial recovery** week of Nov 11 as investors look past midterms selloff.
- **Quantum sector sold off hard** after RGTI Q3 miss (Nov 10): revenue $1.4M vs $3.52M est (-28% YoY); dragged QBTS and IONQ lower.
- **National Grid (NG.) ex-dividend Nov 19** — only 3 days away; must hold by market close Tue Nov 18.
- **IMB full-year results TOMORROW Nov 17** — watch full-year dividend decision and 4% growth guidance.

### Price updates (verify live before trading)
| Ticker | Prev | Now | Change | Note |
|--------|------|-----|--------|------|
| NVDA | $187 | $169 | −10% | Hot CPI + spy overhang; Q3 earnings TOMORROW Nov 17 |
| AVGO | $294 | $299 | +2% | Chip recovery week of Nov 11 |
| TSM | $375 | $380 | +1% | Chip recovery |
| AMD | $449 | $458 | +2% | Chip recovery; MI400 racks shipping |
| GEV | $800 | $815 | +2% | Partial bounce; Argus cut to $1,100 (Buy maintained) |
| CEG | $268 | $285 | +6% | Q3 BEAT: $9.55B revenue, adj. EPS $5.06; FY guide raised to $12.50-12.80; DOE $5B nuclear loan |
| CCJ | $72 | $73 | +1% | Bounced from 52-week low $67.87; Barclays cut to $89 Equal Weight |
| FSLR | $201 | $206 | +2% | $500M buyback; Dec 4 MIP now 18 days away |
| ENPH | $33 | $34 | +3% | Slight recovery; Section 25D secure |
| RKLB | $43 | $40 | −7% | Q3 Nov 9: revenue $267.8M +73% YoY beat; backlog $3.57B +52% QoQ; BUT loss $0.12 vs $0.07 est; Neutron Oct 2027 |
| IONQ | $33 | $29 | −12% | Lock-up expiry Nov 14 fresh overhang; Needham cut to $48 |
| RGTI | $13 | $8 | −38% | Q3 MISS: $1.4M vs $3.52M est; B. Riley cut to $25 |
| QBTS | $13 | $8 | −38% | Sector selloff on RGTI miss; Q3 ~$3.1M flat; B. Riley cut to $27 |
| CRCL | $97 | $87 | −10% | Mizuho "uneventful" despite Q3 beat; crypto sector selloff Nov 5 |
| COIN | $142 | $136 | −4% | Near 52-week low $133.50; Democratic tone; stock-trading launch |

### Key events
- **RGTI Q3 MISS** (Nov 10): revenue $1.4M vs $3.52M consensus; FY2026 $20M guide entirely Q4-dependent on C-DAC acceptance.
- **CEG Q3 BEAT** (Nov 9): revenue $9.55B, adj. EPS $5.06, FY guide raised; DOE $5B nuclear uprates loan; Rhode Island acquisition.
- **RKLB Q3** (Nov 9 after close): revenue $267.8M +73% YoY beat guidance; backlog $3.57B record; BUT loss $0.12 vs $0.07 est; Neutron Oct 2027.
- **IONQ lock-up expiry** Nov 14: post-$2B equity offering sellers now free; Needham cut to $48 from $72.
- **Coinbase launched US stock trading** in November 2026 (platform expansion).

### Income / DIV section
- **NG. ex-dividend NOV 19 (WEDNESDAY) — 3 DAYS AWAY** — most urgent income action; buy before market close Tue Nov 18 to receive Jan 12 2027 payment.
- **IMB full-year results TOMORROW Nov 17** — watch full-year dividend decision; 4% annual growth target in focus.
- **BATS Nov 6 dividend PAID** — confirmed; next ex-div early 2027.

---

## 2026-11-09 — Weekly research refresh

### Macro context
- **Democratic Congress sweep** (Nov 3): markets repriced AI/energy deregulation, crypto sentiment, and SMR permitting; clean energy rallied, AI/crypto/nuclear pulled back.
- **Philadelphia Semiconductor Index** fell ~12% over the week (AI trade unwind, rate environment, sector-wide multiple compression).
- **NVDA**: fell below 200-day MA; Jensen Huang and wife Alice Huang subject to US counterintelligence investigation reported Nov 7 (Huang denied; Nvidia supporting statement).
- **Anthropic (ANT)**: roadshow STARTED week of Nov 9 (the current week); listing target before Thanksgiving (~Nov 20-26 2026) — now ~2 weeks away.
- **RGTI Q3 earnings**: due tomorrow, Nov 10 — do not add ahead of print.
- **RKLB Q3 earnings**: due tonight after close, Nov 9 — do not trade ahead of print.

### Price updates (verify live before trading)
| Ticker | Prev | Now | Change | Note |
|--------|------|-----|--------|------|
| NVDA | $228 | $187 | −18% | Semiconductor selloff; spy allegation overhang; below 200-day MA |
| AVGO | $322 | $294 | −9% | Sector selloff + Democratic sweep uncertainty |
| TSM | $419 | $375 | −10% | Semiconductor selloff; Democratic sweep Taiwan ambiguity |
| AMD | $517 | $449 | −13% | Q3 beat $13.38B; bounced +11% Nov 6; MI400 racks shipping |
| VRT | $240 | $183 | −24% | AI capex selloff + Democratic sweep multiple de-rating |
| MRVL | $245 | $134 | −45% | **THESIS CHANGE** — Lumentum $115B all-stock deal Nov 2 |
| ARM | $242 | $215 | −11% | Q2 FY2027: GAAP EPS miss (timing), non-GAAP beat, revenue beat; FY guidance raised |
| GEV | $1,030 | $800 | −22% | Democratic sweep AI/energy selloff; Q3 beat fundamentals intact |
| OKLO | $30 | $23.55 | −22% | Democratic sweep SMR permitting uncertainty; sector pullback |
| VST | $149 | $158 | +6% | Q3 Adj EBITDA $2.378B record; FY2027 guidance $7.7-8.5B initiated |
| FSLR | $168 | $201 | +20% | Democratic sweep clean energy rally; MIP Dec 4 now 25 days away |
| ENPH | $30 | $33 | +10% | Democratic sweep; residential ITC threat removed |
| SEDG | $30 | $28 | −7% | Q4 guidance miss offset Democratic sweep mild positive |
| PLTR | $176 | $162 | −8% | Q3 MASSIVE BEAT: revenue $2.31B +96% YoY; FY2026 guidance raised to $8.53B; fell on sell-the-news |
| IONQ | $30 | $33 | +10% | Q3 beat; Superion installed at Nvidia Quantum Research Center |
| RGTI | $11 | $13 | +18% | Quantum sector sympathy rally; Q3 earnings Nov 10 (tomorrow) |
| QBTS | $11 | $13 | +16% | Quantum sector sympathy rally; best commercial traction in sector |
| CRCL | $90 | $97 | +8% | Q3 MASSIVE BEAT: adj. EPS $0.84 vs $0.39 consensus |
| COIN | $170 | $142 | −16% | Democratic sweep crypto sentiment headwind; Nov 5 selloff −11.45% |
| AFRM | $66 | $73 | +11% | Range $69-77; BNPL rate headwinds persist |
| SOFI | $20.50 | $16 | −22% | Nov 5 fintech selloff −9%; Democratic CFPB concern |
| HOOD | $101 | $80 | −21% | Nov 5 crypto/fintech selloff −10 to −12% |
| RKLB | $57 | $43 | −25% | Q3 earnings tonight (Nov 9 after close); Neutron delay to 2027 |
| ASTS | $50 | $26 | −48% | SpaceX $8B spectrum spend (competitive threat); shareholder class action |

### Key thesis changes
- **MRVL** (Marvell): announced $115B all-stock acquisition of Lumentum Holdings (Nov 2). Stock fell ~45%. Major thesis pivot — from pure AI ASIC designer to AI silicon + optical networking. Prior analyst PTs ($350-365) under review. **Hold/Reassess** — reduce to a smaller position until deal completion and updated combined-entity guidance.
- **ASTS**: SpaceX $8B spectrum spend entering direct-to-mobile market is a new structural competitive threat. Combined with shareholder class action, the risk profile has risen materially. Do not add; existing holders should consider trimming.
- **PLTR**: Q3 massive beat (revenue $2.31B +96% YoY; FY2026 guidance raised to $8.53B) confirms the AI decision-intelligence thesis. Sell-the-news reaction at ~100x fwd earnings is normal.

### Income/dividend notes updated
- **BATS**: dividend payment Nov 6 confirmed paid
- **NG.**: ex-dividend date Nov 19 — now 10 days away
- **IMB**: full-year results Nov 17 — now 8 days away

---

## 2026-11-02 — Weekly research refresh

### Summary
Earnings season results for key positions: GEV Q3 BEAT (+~9%), SOFI Q3 BEAT (+~13%), FSLR Q3 revenue miss (−~4%), CCJ Q3 MISS (5th consecutive, −~10%). PLTR reports tonight (Nov 2 after close). ARM earnings in 2 days (Nov 4). Anthropic ticker ANT confirmed in public S-1 filing. New addition: MP Materials (MP) to Clean & Batteries. Income watchlist: NG. ex-div 17 days away, IMB full-year results 15 days away.

### Earnings results
- **GEV** $952 → $1,030 (+~9%) — Q3 2026 BEAT (Oct 28 pre-market): revenue $12.6B vs $11.99B consensus (+27% YoY); orders $29B +96% YoY (record); backlog $197B (record); FCF $5.4B; FY2026 guidance raised; share buyback raised to $20B. Thesis strongly reinforced.
- **SOFI** $18.25 → $20.50 (+~13%) — Q3 2026 BEAT (Oct 27): record revenue $1.4B +44% YoY; EPS $0.18 beat consensus $0.17; FY2027 EPS outlook raised to ~$0.90. Digital bank thesis intact.
- **FSLR** $175 → $168 (−~4%) — Q3 2026 revenue MISS (Oct 29): revenue $1.23B vs $1.31B consensus; EPS $5.30 beat; market punished the revenue miss; Dec 4 MIP structural catalyst now 32 days away — thesis intact.
- **CCJ** $80 → $72 (−~10%) — Q3 2026 MISS (Oct 30): 5th consecutive quarterly miss; adj. EPS ~$0 vs $0.23 consensus (verify); Key Lake mill outage; CFO retirement announced. Five consecutive misses raises serious execution concerns — reduced to cautious hold.
- **PLTR** $176 — Q3 2026 REPORTING TONIGHT (Nov 2 after close): consensus EPS ~$0.41, revenue ~$2.18B; no position change before the print.
- **ARM** $242 — Q2 FY2027 earnings NOV 4 (in 2 days): guidance EPS $0.43–0.51, revenue $1.33–1.43B; imminent binary.

### IPO pipeline changes
- **Anthropic**: Public S-1 filed ~Oct 26 — **ticker ANT confirmed** on Nasdaq (previously placeholder ANTP); roadshow targets week of Nov 9; listing target before Thanksgiving (~Nov 20-26 2026). The nearest-term IPO in the pipeline — watch for roadshow pricing news this week.

### New additions
- **MP Materials (MP, NYSE)** — Added to Clean & Batteries genre. Only operating US rare earth mine and processor (Mountain Pass, CA); vertically integrating into NdFeB permanent magnets for EV motors and wind turbines; Chinese rare earth export restrictions (2025) made Mountain Pass a strategic national asset; US DoD contracts; ~$28 (verify live). Revolut: likely.

### Income watchlist updates
- **NG. (National Grid)**: Ex-dividend date NOV 19 2026 is now 17 days away (was 24 days). Income buyers must hold shares before Nov 19 to receive payment on Jan 12 2027 — most time-sensitive income action in the portfolio.
- **IMB (Imperial Brands)**: Full-year results NOV 17 2026 are now 15 days away (was 22 days). Key catalyst for full-year dividend decision and 4% annual growth target confirmation.

### ETF notes updated
- **SMH**: Date ~2 Nov 2026; ARM Nov 4 IMMINENT (2 days); NVDA Nov 17-18 upcoming.
- **BOTZ**: PLTR earnings TONIGHT Nov 2 after close — biggest near-term catalyst for basket.
- **NLR**: GEV beat $1,030 (+~9%) and CCJ miss $72 (5th consecutive) both incorporated. VST Nov 6 and CEG Nov 9 are the next hard catalysts.
- **URA**: CCJ 5th consecutive miss incorporated; Key Lake outage; CFO retirement.
- **ICLN**: FSLR Q3 revenue miss updated; Dec 4 MIP now 32 days away.
- **FINX**: SOFI Q3 beat incorporated; $20.50 price; CRCL Nov 4 earnings next catalyst.

### Dashboard dates
- Research snapshot header: 26 October 2026 → **2 November 2026**
- Disclaimer snapshot date: ~19 Oct 2026 → **~2 Nov 2026**

---

## 2026-10-26 — Weekly research refresh

### Summary
Universe grew to 54 stocks across 7 genres. IONQ thesis pivot (Elisity cybersecurity acquisition + $2B equity offering Oct 12-14) triggered quantum sector sell-off. Semiconductor sector sell-off Oct 15-26 driven by US CPI 3.7% YoY (above estimate) + TSMC cautious 2027 guidance alongside record Q3. SpaceX / SPCX eased from $165 to $147. Rocket Lab Neutron delay to 2027 confirmed. Multiple imminent earnings: GEV Oct 28, CCJ Oct 30, FSLR Oct 29, SOFI Oct 27, PLTR Nov 2, ARM Nov 4. Anthropic: Public S-1 expected filed this week, roadshow targeting Nov 9.

### Key price updates
- **NVDA** fell to ~$228 from $239 — sector sell-off
- **AVGO** fell to ~$322 from $368 — sector sell-off
- **TSM** fell to ~$419 from $510 — sold despite record Q3 ($46.72B +50.9% YoY; Q4 guide $52.3–54.3B record); market priced cautious 2027 guidance optics
- **AMD** fell to ~$517 from $545
- **ARM** fell to ~$242 from $252
- **IONQ** fell to ~$30 from $43 — Elisity acquisition + $2B equity offering
- **RGTI** fell to ~$11 from $17 — quantum sector contagion
- **QBTS** fell to ~$11 from $19 — quantum sector contagion
- **QNT** eased to ~$50 from $54 — quantum sector contagion
- **SPCX** eased to ~$147 from $165 — space sector sell-off
- **RKLB** fell to ~$57 from $75 — Neutron delay to 2027 + space sector sell-off
- **ASTS** fell to ~$50 from $62 — space sector sell-off
- **CEG** eased to ~$268 from $271 — nuclear sector consolidation
- **VST** eased to ~$149 from $152
- **GEV** recovering to ~$952 — imminent Q3 earnings Oct 28
- **FSLR** edged to ~$175 — imminent Q3 earnings Oct 29
- **CCJ** eased to ~$80 — Q3 earnings Oct 30
- **SOFI** edged to ~$18.25 — Q3 earnings Oct 27 imminent
- **PLTR** eased to ~$176 — Q3 earnings Nov 2

### Key events
- **Semiconductor sector sell-off Oct 15-26**: US CPI 3.7% YoY (above estimate) delayed rate-cut timeline; TSMC Q3 beat but cautious 2027 guidance triggered 'AI boom meets reality' profit-taking
- **IONQ double event Oct 12-14**: $1.3B Elisity cybersecurity acquisition + $2B equity offering → quantum sector-wide sell-off
- **RKLB Neutron delay confirmed**: Carbon-composite structural issues push timeline to 2027 (was 2026)
- **CEG Google PPA**: 890 MW across 11 reactor uprates signed Oct 2026
- **DOE $4.2B conditional loan to VST**: Nuclear uprate funding confirmed Oct 5
- **Oklo DOE Nuclear Energy Launch Pad**: Selected Oct 13 for Groves 2 Forge advancement
- **BWXT $1.5B DUECE contract**: DOE NNSA contract for HALEU centrifuge pilot plant in Tennessee

### IPO pipeline
- **Anthropic**: Pre-IPO Investor Day Oct 14 COMPLETED; Public S-1 expected ~Oct 24-25; roadshow targeting Nov 9 week; listing before Thanksgiving (~Nov 20-26 2026); $2T S-1 valuation; ticker TBA (ANTP placeholder)
- **OpenAI**: Definitively 2027; Sep window not used per CFO Sarah Friar

### ETF prices updated (~26 Oct 2026)
SMH $560 · BOTZ $35 · URA $53 · NLR $104 · ICLN $16 · LIT $76 · ITA $237 · UFO $38 · QTUM $112 · FINX $27 · XBI $153 · IBB $210

---

## 2026-10-19 — Weekly research refresh

### Summary
Universe grew from 54 to 55 stocks (added CBRS — Cerebras Systems, CS-4 chip launched). Google–Constellation Energy nuclear PPA signed Oct 14 (890 MW). VST DOE $4.2B conditional loan Oct 5. Circle (CRCL) co-founder CFO departed Sep 25 — governance shock. SOFI SoFiUSD Mastercard stablecoin launched Sep 22. SpaceX Starship Flight 14 orbital milestone Sep 28 — first operational Starlink payload deployed. IONQ Elisity cybersecurity acquisition flagged.

### Key additions / changes
- **CBRS** (Cerebras Systems) — Added to AI & Compute; CS-4 fastest AI accelerator; IPO'd May 14 2026 at $185; backlog $25.4B
- **CRCL (Circle)**: CFO + co-founder departure Sep 25 (governance shock); stock fell to ~$82 lows before partial recovery; USDC $77B intact
- **VST**: DOE $4.2B conditional loan for nuclear uprates Oct 5 announced
- **CEG**: Google PPA 890 MW across 11 reactor uprates signed Oct 2026
- **SOFI**: SoFiUSD Mastercard stablecoin settlement service launched Sep 22
- **RKLB**: Neutron delay to 2027 due to carbon-composite structural issues confirmed

### ETF prices updated (~19 Oct 2026)
SMH $580 · BOTZ $36 · URA $55 · NLR $108 · ICLN $17 · LIT $78 · ITA $240 · UFO $42 · QTUM $120 · FINX $28 · XBI $155 · IBB $212

---

## 2026-10-05 — Weekly research refresh

### Summary
Universe at 54 stocks (added HOOD, PYPL, XNDU, IQMX, CBRS). Anthropic Investor Day Oct 14 scheduled. Nuclear sector spike Oct 6: Google–CEG nuclear PPA triggering +10-15% moves across CEG, OKLO, NLR, URA. BWXT $1.5B DUECE DOE contract. IONQ double-events flagged (Elisity + $2B offering). Kraken IPO pushed to 2027.

### Key price moves (Oct 5)
- **CEG** recovered to ~$295 from ~$237 — Google PPA Oct 14 spike
- **OKLO** recovered to ~$32 — DOE Nuclear Energy Launch Pad
- **CCJ** $80.93 — uranium sector strength
- **BWXT** recovered to ~$162 — $1.5B DUECE contract

---

## 2026-09-28 — Weekly research refresh

### Summary
Universe grew from 50 to 54 stocks (added CBRS, NTRA, HOOD, PYPL). Starship Flight 14 orbital milestone Sep 28. CLARITY Act signed Sep 3 — crypto regulatory clarity landmark. KRMN Walker Precision Engineering acquisition completed Sep 1. Section 232 MIP signed Aug 6, effective Dec 4. Anthropic confidential S-1 filed Jun 1 — Oct 2026 Nasdaq target.

### Key additions
- **NTRA** (Natera) — Frontier biotech / liquid biopsy; Signatera MRD test; Q2 beat; Japan PMDA approval
- **HOOD** (Robinhood) — Fintech; Q2 EPS $0.62 beat; 56.65% EBITDA margin
- **PYPL** (PayPal) — Fintech; PYUSD/GENIUS Act; Fastlane 1-click checkout

### Key events
- **CLARITY Act signed Sep 3** — landmark US crypto/stablecoin regulation
- **Starship Flight 14 orbital Sep 28** — first operational Starlink V3 payload deployed
- **KRMN Walker Precision acquisition Sep 1** — European missile/guidance components
- **MO Q3 2026**: 61st consecutive annual dividend increase confirmed

---

## 2026-09-07 — Weekly research refresh

### Summary
Universe at 50 stocks. Bloom Energy Q2 BEAT (revenue $1.07B +166% YoY, EPS $0.78 vs $0.41 est; FY guidance raised to $3.9–4.2B). Affinity Q4 FY2026 MASSIVE BEAT (EPS $4.62 vs $0.85). IONQ Superion 256-qubit Sep 8; real-time error correction decoder Sep 22. RGTI 100x speedup milestone Sep 2.

### Key price updates (~7 Sep 2026)
- **BE** surged from ~$195 to ~$281 post-Q2 beat before class action pullback to ~$266
- **AFRM** surged on Q4 FY2026 beat: EPS $4.62 vs $0.85 consensus; GMV $14.1B +36%
- **IONQ** $35 — Superion 256-qubit milestone Sep 8; real-time error correction Sep 22
- **RGTI** $17 — 100x speedup milestone Sep 2; $100M CHIPS Act DoC grant Sep 9

---

## 2026-08-18 — Weekly research refresh

### Summary
Universe grew from 46 to 50 stocks. Nubank Mexican bank authorisation received Jul 10. GEV received Venture Global (later Oct 15 deal). Crypto section refreshed for the first time (~Aug 2026 prices). Circle CLARITY Act Sep 3 tailwind in preview. KLAR H1 2026 results Aug 18 beat.

### Key additions
- **CHYM** (Chime Financial) — Fintech; listed Nasdaq Jun 2025; Q2 revenue +27% YoY; FY guidance $2.725-2.745B; GAAP profitable
- **KLAR** (Klarna Group) — Fintech; BNPL to full neobank; H1 2026 beat; US bank application
- **CRCL** (Circle Internet Group) — Fintech; USDC issuer; GENIUS Act beneficiary; IBM patent portfolio

### Key price updates (~18 Aug 2026)
- **AMPX** fell sharply to ~$8.50 from $12.22 despite Q2 beat — investigate before adding
- **KLAR** up to ~$20 on H1 2026 beat

---

## 2026-08-04 — Weekly research refresh

### Summary
Universe grew from 43 to 46 stocks. FSLR Section 232 MIP signed Aug 6 (effective Dec 4). Cerebras CS-4 / Supernova event Sep 2026. GEV Q2 EPS miss but revenue beat. Nubank Mexican bank authorisation. ERAS Phase 1 confirmed partial responses. US uranium rally: UUUU +39%, UEC +38%, DNN +33%.

### Key additions
- **ERAS** (Erasca) — Frontier biotech; ERAS-0015 Phase 1 confirmed partial responses; +700%+ prior 12M
- **RXRX** (Recursion Pharma) — AI drug discovery; Big Pharma partnerships
- **QS** (QuantumScape) — Solid-state battery; Honda added as OEM alongside VW

### Key events
- **Section 232 MIP signed Aug 6** — minimum import prices for solar cells/modules, effective Dec 4
- **August uranium sector rally** — UUUU +39%, UEC +38%, DNN +33%; uranium spot $88-89/lb

---

## 2026-08-03 — Weekly research refresh

### Summary
Universe at 43 stocks. Nuclear stocks: VanEck URA ETF +16% in August — best August since January. BWXT $1.5B DUECE contract previewed. LEU added (HALEU enricher). OKLO Groves first criticality Aug 5. IONQ SkyWater Foundry acquisition.

### Key price updates (~3 Aug 2026)
- **CCJ** +$12.93 to $100.93 — nuclear sentiment improving, FY revenue guidance strong
- **BWXT** +$30.65 to $205.65 — Navy contracts firm, medical isotopes growing (+13.1% YTD)
- **CEG** recovered to ~$295 from $237
- **OKLO** fell to $41.09 from $44 (down 73% from 52-wk high) but bounced +11.5% on 2 Aug
- **SPCX** fell to $108.37 — near 52-week low $107.01; 6 members of Congress bought shares
- **XNDU** collapsed to ~$3.50 from $10.24 (-65.3% since SPAC listing)
- **HOOD** fell to $88.67 from $121.70 (-27%) on crypto revenue decline
- **TLN** fell to $332.54 from $386; **CRWV** fell to $71.11 — near 52-week low $60.55
- **NBIS** spiked +19% on 21 Jul on Nvidia stake report, settled at $186.70
- **INFQ** +13% to $9.98 (one of few quantum positives this week)
- **KRMN** S&P SmallCap 600 inclusion in July

### IPO pipeline changes
- **Added: DeepSeek** (~$71B valuation, $1.5B pre-IPO raise, target 2026-2027; China-domiciled — UK investor access likely blocked; monitor only)

### Data corrections
- **AMPX** price now $10.13 (was null — now verifiable)
- **LEU** set to null (52-week range $144-$464 — too volatile for a static snapshot; verify live; Q2 earnings 11 Aug)

## 2026-07-27 — Weekly Research Refresh

### Summary
Universe grew from 65 to 69 stocks (added XNDU, IQMX, HOOD, PYPL). All prices refreshed to ~27 Jul 2026. GEV Q2 EPS miss updated. Quantum sector-wide pullback noted. IPO pipeline: Stripe valuation doubled to $159B (internal tender), Kraken added (IPO paused). ETF prices refreshed.

### Added (4 new stocks)
**Quantum (7 → 9):**
- **XNDU** (Xanadu Quantum Technologies — photonic QC pioneer; listed Nasdaq via SPAC Mar 2026; PennyLane framework is industry standard; IBM/Microsoft/Amazon partnerships; targeting fault-tolerant photonic QC 2030; ~$10.24)
- **IQMX** (IQM Quantum Computers — Finnish superconducting QPU maker; listed Nasdaq 2 Jul 2026 via RAAQ SPAC merger; net proceeds ~$233.5M; national lab customers incl CSC Finland; co-design QPU approach; ~$10.75)

**Fintech & Other (9 → 11):**
- **HOOD** (Robinhood Markets — US retail brokerage becoming full fintech: crypto +100% YoY, IRA+match, Gold Card; GENIUS Act stablecoin tailwind; avg analyst PT $152.10; ~$121.70)
- **PYPL** (PayPal Holdings — PYUSD stablecoin under GENIUS Act; Fastlane 1-click checkout rollout; 430M+ accounts; profitable with buyback; most analysts Buy/Hold despite Mizuho Sell; ~$59.81)

### Key Price and Thesis Updates
- **GEV**: $1182 → $1015 — Q2 2026 reported 22 Jul: revenue $11.1B beat but EPS $2.47 missed $3.17 consensus (-22%); risknote updated; wind segment still loss-making
- **NVDA**: $210 → $207; AMD: $558 → $522; VRT: $324 → $291; ALAB: $346 → $292; CRDO: $259 → $213
- **MRVL**: null → $193 (price now available)
- **BWXT**: null → $175 (price now available); KTOS: null → $47; RCAT: null → $7.64
- **SPCX**: $145.30 → $115 (-49% from $225 peak; -21% from prior dashboard)
- **CRWV**: $86 → $73 (-56% from $166 IPO peak; Meta self-build threat)
- **QNT**: $73 → $52.51 (off $86.79 ATH Jul 6; confirmed Nasdaq-listed Jun 4 2026)
- **IONQ**: $43.05 → $33 (-23%); RGTI: $21.17 → $14.10 (-33%); QBTS: $20.09 → $16.92
- **BE**: $240 → $186 (Hunterbrook short-seller report Jul 2026)
- **ENPH**: $44.94 → $36; SEDG: $55.50 → $45; QS: $7 → $4.89
- **UUUU**: $22 → $11.30 (-49%); UEC: $15 → $9.83; DNN: $3.22 → $2.91
- **ASTS**: $87 → $64; RKLB: $74 → $69; PLTR: $132 → $122
- **CRCL**: $67 → $61; KLAR: $19.62 → $17.37; SERV: $5.96 → $4.81
- **AFRM**: ~$83 (flat from $83.70; Goldman PT $106, Baird PT $82, Truist PT $83; earnings 26 Aug)
- **RXRX**: $2.94 → $3.01 (slight recovery); NU: $13.80 → $14.08; SOFI: $18.24 → $16.65
- **INFQ**: null → $9 (price now available)

### IPO Pipeline Updates
- **Stripe**: valuation revised from ~$70B (secondary market) to ~$159B (Jul 2026 internal tender offer) — more than doubled
- **Kraken** (NEW): added to pipeline; IPO process paused Mar 2026 citing volatile conditions; ~$10B valuation; 2027 at earliest
- **Anthropic**: timing and valuation unchanged (~$965B, Oct 2026 Nasdaq target)
- **OpenAI**: remains 2027 per CFO Sarah Friar
- **Databricks**: 2027 at earliest; raising at higher private round ($165-175B)

### Dashboard Changes
- Header date updated to "27 July 2026"
- Live chart Quantum tab: added XNDU, IQMX
- Live chart Fintech tab: added HOOD, PYPL (replaced SERV, ERAS which remain in table)
- ETF prices and notes refreshed for all 12 ETFs

### REVOLUT_WATCHLIST.md
- Tier 1 (yes): added HOOD, PYPL
- Tier 3 (unsure/Trading 212): added XNDU
- Trading 212 only: added IQMX
- Last-updated date: 2026-07-27

---

## 2026-07-20 — Weekly Research Refresh

### Summary
Universe grew from 61 to 65 stocks (removed BBAI; added MRVL, BWXT, KTOS, RCAT, INFQ). All 65 prices refreshed to ~20 Jul 2026 levels. IPO pipeline expanded with Stripe and Discord. Key risknotes updated for FLNC (insider selling), BE (Hunterbrook short attack), VOYG (MS Underweight), PLTR (new ATH).

### Added (5 new stocks)
**AI & Compute:** MRVL (Marvell Technology — custom AI ASIC designer for Google/Amazon/Microsoft hyperscalers; electro-optics leader; direct AVGO competitor in co-packaged optics)

**Energy & Nuclear:** BWXT (BWX Technologies — sole US supplier of naval nuclear reactor components; SMR parts for BWRX-300; medical radioisotopes; steady defence-industrial compounder)

**Defence & Space:** KTOS (Kratos Defense — XQ-58A Valkyrie loyal-wingman drone, hypersonic target vehicles, multi-domain C2 systems; pure-play autonomous combat platforms), RCAT (Red Cat Holdings — NDAA-compliant Teal 2/Black Widow combat drones for US Army/SOCOM; primary beneficiary of DJI military ban)

**Quantum:** INFQ (Infleqtion — neutral-atom quantum sensing and computing; Topspin gravimeter + Hilbert cloud processor; DARPA/DoE/AFRL contracts; freshly listed)

### Removed
- BBAI (BigBear.ai) — thesis deteriorating: drifted to $3.27, persistent losses, backlog growth decelerating; replaced by higher-quality defence AI names (PLTR, KTOS)

### IPO Pipeline Updates
- **Anthropic**: ARR updated to ~$47B (up from ~$30B prior estimate); S-1 timing unchanged, Oct 2026 Nasdaq target remains
- **OpenAI**: Confidential S-1 filed 8 Jun 2026 but listing delayed to 2027 per CFO Sarah Friar; still at ~$852B valuation / ~$25B ARR
- **Databricks**: ARR updated to $6.9B (up from $5.4B); CEO confirmed 2027 earliest; raising at higher private valuation
- **Stripe** (NEW): ~$70B secondary market valuation; profitable, no urgency to list; 2027 candidate; $1T+ annual payment volume
- **Discord** (NEW): ~$15B; confidential S-1 filed Jan 2026; 150M+ monthly users; 2026/2027 target

### Key Price and Risknote Updates
- VST: $143 → $158 (+10% Jul 2026 recovery on strong Texas power price data)
- PLTR: $127 → $132 (new all-time high; risknote updated)
- ERAS: $12 → $17.90 (Phase 1 RAS/MAPK data catalysts; still verify live)
- RXRX: $8 → $2.94 (negative trial data pressure and sector rotation; still verify live)
- BE: risknote updated — Hunterbrook Research short-seller report (Jul 2026) flagged aggressive revenue recognition, caused sharp intraday drop
- FLNC: risknote updated — $479M in insider share sales flagged as major overhang
- VOYG: risknote updated — Morgan Stanley initiated Underweight Jul 2026, citing limited post-Astrobotic revenue visibility
- ANET: thesis updated with analyst upgrades in early Jul 2026

### Dashboard Changes
- Header date updated to "20 July 2026"
- Chart genre tabs: added MRVL (AI & Compute), BWXT (Energy & Nuclear), KTOS (Defence & Space), INFQ (Quantum)
- Ticker tape unchanged (existing 6 names represent all genres)

### REVOLUT_WATCHLIST.md
- Tier 2 (likely): added MRVL, BWXT, KTOS, RCAT; removed BBAI
- Tier 3 (Trading 212): added INFQ
- Pipeline: added Stripe, Discord

---

## 2026-07-13 — Weekly Research Refresh

### Summary
Major expansion: 61 stocks across 6 genres (up from 35). SpaceX moved from IPO pipeline to watchlist following its June 2026 NYSE listing as SPCX. Anthropic S-1 updated after confidential filing. All prices refreshed to 13 July 2026 levels.

### Added (26 new stocks)
**AI & Compute:** ANET (Arista Networks, $188 — networking backbone for AI clusters), ETN (Eaton Corp, $403 — AI power infrastructure, data centre expansion)

**Energy & Nuclear:** CEG (Constellation Energy, $251 — largest US nuclear fleet, Microsoft PPA), VST (Vistra Energy, $143 — nuclear + nat gas, AI data centre power), TLN (Talen Energy, $386 — Amazon nuclear campus deal), UUUU (Energy Fuels, $22 — uranium + rare earths), UEC (Uranium Energy Corp, $15 — US uranium producer), DNN (Denison Mines, $3.22 — Canadian uranium, Phoenix ISR project)

**Clean & Batteries:** ALB (Albemarle, $128 — #1 global lithium, EV supply chain), SQM ($73 — Chilean lithium, EV/battery demand), SEDG (SolarEdge, $55.50 — inverters rebounding from 2025 trough), BE (Bloom Energy, $240 — solid-oxide fuel cells, data centre power), SLDP (Solid Power, $3.40 — solid-state battery moonshot, BMW/Ford partnerships), ARRY (Array Technologies, $6.80 — utility-scale solar trackers, post-oversupply recovery)

**Defence & Space:** SPCX (SpaceX, $145.30 — moved from IPO pipeline, NYSE-listed June 2026), AVAV (AeroVironment, $157.78 — drone warfare leader, Ukraine/Taiwan demand), PLTR (Palantir, $127 — AI defence analytics, AIP platform), RKLB (Rocket Lab, $74 — small-sat launches + MECO acquisition), ASTS (AST SpaceMobile, $87 — direct-to-cell satellite connectivity, AT&T/Verizon deals)

**Quantum:** QNT (Quanta Computing, $73 — quantum cloud access), QUBT (Quantum Computing Inc, $8.71 — photonic chip focus), ARQQ (Arqit Quantum, $19.31 — satellite-based quantum encryption)

**Fintech & Other:** COIN (Coinbase, $159.80 — crypto infrastructure, regulated US exchange), AFRM (Affirm, $83.70 — BNPL leader, Apple Pay integration), NU (Nu Holdings, $13.80 — largest digital bank in Latin America), SOFI (SoFi Technologies, $18.24 — US digital bank, student loan recovery), RXRX (Recursion Pharma, $8 — AI drug discovery, NVIDIA-backed)

### Removed
- SpaceX from IPO pipeline → moved to Defence & Space as SPCX (NYSE-listed 12 June 2026)
- Genesys from IPO pipeline (stale — no IPO activity, private equity still holds)

### IPO Pipeline Updates
- **Anthropic**: Confidential S-1 filed 1 Jun 2026; targeting Oct 2026 Nasdaq; ~$965B valuation
- **OpenAI**: Late 2026/early 2027; ~$852B valuation; ~$25B ARR
- **Databricks**: 2027 at earliest; CEO ruled out 2026
- **Plaid**: Weighing IPO per Bloomberg 1 Jul 2026; ~$8B valuation
- **Canva** (NEW): $42B secondary valuation; 2026/2027 candidate

### Key Price Moves Captured
- NBIS −17% (2 Jul 2026): Meta announced self-build AI silicon → cuts reliance on third-party ASICs; risk note updated
- CRWV −14% (2 Jul 2026): same Meta self-build news hit AI infrastructure plays
- NVDA +12% (10 Jul 2026): Q2 FY2027 guidance beat; Blackwell Ultra demand surge
- PLTR +28% ytd: AIP federal contracts pipeline accelerating
- SPCX $145.30 at listing (12 Jun 2026): SpaceX NYSE debut

### ETF Prices Updated (July 2026)
SMH $612 · BOTZ $36.54 · URA $43.08 · NLR $112 · ICLN $19.25 · LIT $70.75 · ITA $242 · UFO $47.40 · QTUM $154 · FINX $24.82 · XBI $158 · IBB $192

### Dashboard Changes
- Header date updated to "13 July 2026"
- Ticker tape updated with SPCX, CEG, QNT, PLTR, COIN, AVGO
- Live chart genre tabs updated with new symbols across all 6 genres

---

## 2026-07-09 — Prior Refresh
See RESEARCH_NOTES.md for notes from that cycle.
