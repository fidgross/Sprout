# Physical and supply-chain constraints on AWS's data-centre build-out (2024 to December 30, 2026; outlook for 2027)

Notes on method and reliability, for the writer:

- Research date: December 30, 2026. All facts come from web-search result summaries. Direct page fetches were blocked by this environment's network policy, so I could not open transcripts, filings or articles to check wording. Treat every quotation as "as reported in search summaries".
- Tags used below: **[older]** = a 2024–2025 fact kept for baseline; **[secondary]** = an aggregator, blog or tracker relaying a primary source I could not open; **[single-source]** = found in one place only; **[unverified]** = a claim I could not corroborate and would not print without checking.
- Several large H2 2026 events sit outside my scope but change the backdrop, and each appears below where it bears on infrastructure: the Democratic midterm sweep (November 3, 2026), an AI equity and credit sell-off (October–December 2026), Fed tightening (December 9, 2026), and Jensen Huang's resignation as Nvidia CEO (November 12, 2026).

## 1. Power capacity: how much AWS operates, added and plans, and whether capacity is the limiting factor

### Takeaway
AWS added 3.9 GW in 2025, says it is bringing on more than 1 GW a quarter in 2026 and will double total power capacity by end-2027, yet Jassy says supply will fall short of demand in both 2026 and 2027. The constraint did not ease during 2026: backlog rose from $364B to $578B in two quarters, and what management names as the bottleneck widened from "power" (2025) to a rotating set of chips, memory, power, data-centre shells and, by December 2026, capital.

### Cited Findings

Capacity numbers
- [older] Q2 2025 call (July 31, 2025): Jassy said "the single biggest constraint is power", with intermittent constraints on chips and server components — [Yahoo Finance transcript](https://finance.yahoo.com/quote/AMZ1.HA/earnings/AMZ1.HA-Q2-2025-earnings_call-341150.html)
- [older] Q3 2025 call (October 30, 2025): more than 3.8 GW of AWS power added in the prior 12 months, with a plan to double total capacity by 2027 — [AOL transcript](https://www.aol.com/finance/amazon-amzn-q3-2025-earnings-114142905.html)
- April 9, 2026 shareholder letter: AWS added 3.9 GW of new power capacity in 2025, expects to double total power capacity by the end of 2027, and is "monetizing that capacity as fast as it's installed"; "we still have capacity constraints that yield unserved demand" — [Amazon 2025 shareholder letter](https://www.aboutamazon.com/news/company-news/amazon-ceo-andy-jassy-2025-letter-to-shareholders)
- Same letter: two large customers asked to buy all of AWS's Graviton capacity for 2026 and Amazon declined; the custom-chip business runs above a $20B annual revenue rate — [Network World](https://www.networkworld.com/article/4157477/ai-demand-is-so-high-aws-customers-are-trying-to-buy-out-its-entire-capacity.html)
- July 30, 2026 (Q2 call): AWS "remains on pace to double its power capacity by the end of 2027, compared with 2025" — [Fortune](https://fortune.com/2026/07/30/andy-jassy-amazon-capex-demand-aws-pga-tour/)
- December 2026 (re:Invent coverage): Jassy has said AWS is bringing online more than 1 GW each quarter; AWS says it recovers a further ~750 MW a year through power-routing optimisation and server density; the time from signing a data-centre lease to running it fell from about 30 months to about 12 — [Data Center Dynamics](https://www.datacenterdynamics.com/en/analysis/aws-reinvent-2026-amazon-ai-cloud-data-center/)
- October 29, 2026 (Q3 call): "installing an AI accelerator about every 14 seconds"; customer capacity deals of "hundreds of megawatts or sometimes up to a gigawatt" are reserved well in advance, giving visibility into 2027, 2028 and some of 2029. No gigawatts-added figure for 2026 surfaced — [Yahoo Finance transcript](https://finance.yahoo.com/markets/stocks/articles/amazon-amzn-q3-2026-earnings-164601177.html)

Demand, backlog and spend (the other side of the capacity gap)
- February 5, 2026 (Q4 2025 call): 2026 capex guided to about $200B (2025: roughly $125–131B, sources differ); Jassy said AWS could grow faster with more capacity; shares fell more than 10% — [GeekWire](https://www.geekwire.com/2026/amazon-stock-sinks-10-after-q4-profit-miss-as-jassy-signals-200b-in-capital-spending/)
- April 29, 2026 (Q1 call): AWS revenue $37.6B, +28%; backlog $364B excluding the Anthropic deal; Q1 cash capex $43.2B; "the cost of components, particularly memory, has skyrocketed"; "there's just not enough capacity for the amount of demand" — [Yahoo Finance transcript](https://finance.yahoo.com/markets/stocks/articles/amazon-amzn-q1-2026-earnings-231035986.html)
- July 30, 2026 (Q2 call): AWS +36.7%, $169B run rate, backlog $496B, operating margin about 39%; 2026 capex guide raised from $200B to $220B, mainly on memory cost; "we will still not have enough capacity to meet all the demand we have in 2026, and I believe this dynamic will also be true in 2027" — [Yahoo Finance highlights](https://finance.yahoo.com/markets/stocks/articles/amazon-com-inc-amzn-q2-050224093.html); [Fortune](https://fortune.com/2026/07/30/andy-jassy-amazon-capex-demand-aws-pga-tour/)
- [secondary] Jassy: "Most of our AI capacity these days is being contracted for at least five-year terms" — [CIO.inc](https://www.cio.inc/aws-capacity-largely-booked-through-2027-as-ai-demand-surges-a-33207)
- October 29, 2026 (Q3 call): AWS revenue about $46B, +39.3% (sixth straight quarter of acceleration), $184B run rate, +$3.8B sequentially; backlog $578B; Q3 cash capex $75.9B; 2026 cash capex still about $220B, with "meaningfully more in 2027" — [Yahoo Finance highlights](https://finance.yahoo.com/markets/stocks/articles/amazon-com-inc-amzn-q3-051330166.html); [Amazon](https://www.aboutamazon.com/news/company-news/aws-growth-ai-demand-q3-2026-earnings)
- [secondary] Same call: Jassy said AWS can grow "north of 40%" in both 2027 and 2028; Graviton and Trainium revenue commitments each rose more than 20-fold year on year — [BigGo Finance](https://finance.biggo.com/news/ef681f0f-ae38-481c-b7cf-649ddcad79b3)
- Anchor contracts: Anthropic (April 20, 2026) secured up to 5 GW on AWS, with about 1 GW due by end-2026, and committed at least $110B of spend from May 2026 to April 2036 regardless of usage — [Anthropic SEC filing](https://www.sec.gov/Archives/edgar/data/0002130357/000213035726000005/filename1.htm); [Converge Digest](https://convergedigest.com/anthropic-secures-5-gw-of-ai-compute-in-expanded-100b-aws-deal/)
- OpenAI (February 27, 2026) will take about 2 GW of Trainium capacity and expanded its $38B AWS contract by $100B over eight years; Amazon is investing $50B in OpenAI — [Data Center Dynamics](https://www.datacenterdynamics.com/en/news/openai-to-use-2gw-of-trainium-on-aws-expand-amazon-cloud-contract-by-100bn/); [OpenAI](https://openai.com/index/amazon-partnership/)

What management names as the constraint
- December 2026 (re:Invent): Garman said "there is far more demand than there is supply" and that the limiter rotates between chips, data centres, memory and disks: "When you resolve one bottleneck, another constraint tends to emerge" — [Yahoo Finance](https://finance.yahoo.com/technology/article/amazon-aws-ceo-matt-garman-says-the-ai-crunch-is-getting-worse-far-more-demand-than-supply-165215380.html)
- December 9, 2026 (Big Technology Podcast): Garman said demand "might be 2X, it might be 4X" of supply, AWS is "materially supply constrained", and "we're in some ways capital constrained as an industry"; AWS spent over $200B of capital in the past year and is landing 2 million Nvidia chips over the next two years — [TIKR](https://www.tikr.com/blog/aws-is-materially-supply-constrained-today-says-its-ceo-so-much-for-an-ai-glut); [BigGo Finance](https://finance.biggo.com/news/4dd9fc5a6ab7087c)
- [secondary] Peter DeSantis told Bloomberg that securing enough TSMC supply is Amazon's key chip constraint — [RCR Tech](https://rcrtech.com/semiconductor-news/amazon-may-sell-trainium-outside-aws/)
- October 20, 2026 (Business Insider, relayed): an internal "Early Rack Receipt" process had AWS take about $5B of Nvidia GB300 racks early in August and about $3B a month after; some sites had floor space but not enough power, so racks were staged in warehouses. Amazon called staging "best business practice" — [Yahoo Finance](https://finance.yahoo.com/technology/ai/articles/amazons-nvidia-chips-sitting-warehouses-180630226.html); [Benzinga](https://www.benzinga.com/markets/prediction-markets/26/10/62506868/amazon-nvidia-chips-warehouses-power)
- [secondary] Same reporting: AWS CFO John Felton told staff "You've taken us free cash flow negative as a company"; an infrastructure VP called the AI business "hugely free cash flow negative", possibly for a couple of years — [BigGo Finance](https://finance.biggo.com/news/36825665-245a-4a0c-b5b5-7ddf96fa7b8c)
- AWS raised EC2 Capacity Block (reserved GPU) prices about 15% in January 2026 and about 20% on July 1, 2026 — [The Register](https://www.theregister.com/2026/01/05/aws_price_increase/); [Yahoo Finance](https://finance.yahoo.com/technology/ai/articles/aws-raising-gpu-instance-prices-134420295.html)

### Inferences
- Backlog is growing faster than AWS can convert it. Backlog divided by annualised revenue rose from about 2.4x (Q1 2026: $364B / $150B) to 2.9x (Q2: $496B / $169B) to 3.1x (Q3: $578B / $184B). That is a tightening constraint, not an easing one.
- Customer concentration in the backlog is high. Anthropic (at least $110B) plus OpenAI ($138B) equals about $248B, or roughly 43% of the Q3 backlog, if both are fully counted. Whether they are fully counted is not confirmed.
- The doubling target implies a much faster 2027. If AWS adds a little over 4 GW in 2026 (more than 1 GW a quarter), then doubling the end-2025 base by end-2027 requires 2027 additions well above the 2026 pace unless that base was under about 8 GW. The base is undisclosed, so this cannot be pinned down.
- Scorecard of what binds AWS going into 2027, drawing on the sections below:

| Bottleneck | Direction during 2026 | Basis |
|---|---|---|
| Grid power in PJM (Virginia, Pennsylvania, Ohio, Indiana) | Tightening | Capacity shortfall 6.8 GW to 16.3 GW; curtailment warnings for summer 2027 |
| Texas grid access | Tightened, then partly reopened | August freeze, November restart, new governor |
| On-site gas and turbines | Static and sold out | OEM slots gone past 2030 |
| Transformers and switchgear | Static to tightening | 160-week-plus lead times |
| Advanced chips (TSMC N3, CoWoS) | Static, tight | "Gap still quite big"; N3 booked into 2027 |
| Memory (HBM, DRAM) | Tightened sharply; price rises slowing | 2027 HBM sold out at all three makers |
| Optics, liquid cooling | Tightening pockets | InP lasers about 30% short |
| Local permitting and politics | Tightening | Two Amazon withdrawals; midterm results |
| Capital and credit | Newly binding at the margin | Negative free cash flow; $80B secured facility; wider spreads |

- The Business Insider report suggests that in H2 2026 powered, ready floor space lagged chip deliveries at some AWS sites. That is the reverse of 2023–2024, when chips were the gating item.
- Garman's December "capital constrained" remark is new language from AWS leadership. It suggests that the pace-setter for 2027 may be how much Amazon is willing to fund ahead of revenue, on top of physical limits.

### Gaps
- AWS has never published its total gigawatts in operation, so the end-2025 base and the end-2027 target cannot be stated in gigawatts. A third-party estimate (Cleanview: 13.9 GW operating, 44 GW in development) appeared in a search summary, but I could not tie it to a page.
- No gigawatts-added figure for 2026 (year to date or trailing 12 months) surfaced from the Q2 or Q3 2026 calls or re:Invent 2026.
- I could not confirm from a transcript whether Jassy named power specifically as the top constraint on the October 29, 2026 call.
- The "north of 40% in 2027 and 2028" remark rests on secondary summaries; the exact wording and conditions need a transcript check.

## 2. Major AWS data-centre campuses and investments, 2025–2026

### Takeaway
AWS's announced US commitments since 2024 sum to more than $115B across six states (Indiana, Mississippi, Louisiana, Missouri, North Carolina, Pennsylvania) before counting Georgia, Virginia and Texas, and are increasingly paired with dedicated generation (Indiana gas, Texas off-grid gas, Pennsylvania nuclear and gas). Most are multi-year builds whose large power blocks arrive in 2028–2031, so 2027 capacity depends mainly on sites already under construction: Indiana, Mississippi, Pennsylvania, North Carolina, Virginia and Ohio.

### Cited Findings

United States
- Project Rainier, New Carlisle, Indiana: live since October 2025 with nearly 500,000 Trainium2 chips [older]; full build is about 2.2 GW and about 30 buildings; trackers put running IT load at roughly 0.9–1.0 GW in October 2026; first 345 kV substations had a December 15, 2026 in-service date for an initial ~1.1 GW of firm delivery [secondary] — [AI Compute Tracker](https://aicomputetracker.com/buildout/aws-rainier/); [Data Center Census](https://datacentercensus.com/dc/project-rainier-new-carlisle-in)
- July 23, 2026: AWS investment at the St. Joseph County campus passed $13.8B, above the original $11B goal — [WNDU](https://www.wndu.com/2026/07/23/amazon-web-services-investment-st-joseph-county-data-center-campus-surpasses-138-billion/)
- [unverified] One Substack piece claims AWS paused Rainier in mid-2026 about half-built; nothing else supports this — [Measured AI](https://measuredai.substack.com/p/aws-new-carlisle-data-center-campus)
- Indiana overall: $33B combined across New Carlisle, Hobart and Wheatfield; ground broken on the $7B "Project Rise" at Wheatfield — [Data Center Dynamics](https://www.datacenterdynamics.com/en/news/aws-breaks-ground-on-7bn-data-center-in-indiana/)
- Indiana power: NIPSCO's affiliate GenCo will build two 1,300 MW gas units and a 400 MW battery (about $7B, paid for by Amazon); state approval came in June 2026, amendments in November 2026, FERC authorisation on November 19, 2026; the gas plant is now expected in 2030 — [Utility Dive](https://www.utilitydive.com/news/nisource-nipsco-amazon-data-centers-indiana/806396/); [Indiana Utility Regulatory Commission order](https://www.in.gov/iurc/files/ord_46322_061726.pdf); [VoltGrid News](https://voltgridnews.com/story/nipsco-genco-gas-plant-for-amazon-now-expected-in-2030)
- Mississippi: commitment raised to $25B on April 10, 2026, including the Madison County campus, a $3B Warren County (Vicksburg) campus announced November 2025, and a $1B conversion of the former Delphi plant in Hinds County — [Data Center Dynamics](https://www.datacenterdynamics.com/en/news/aws-scales-up-investment-commitment-for-mississippi-data-centers-to-25bn/)
- Louisiana: $12B pledged in February 2026, raised to $18B in August 2026 with a $6B third campus in Shreveport — [Data Center Dynamics](https://www.datacenterdynamics.com/en/news/aws-pledges-6bn-investment-in-data-center-campus-in-shreveport-louisiana/)
- [secondary] Missouri: $10B, 1,000-acre campus in Montgomery County ("Project Green"), June 2026 — [iRecruit](https://www.irecruit.co/insights/amazon-commits-10b-missouri-data-center-campus)
- Texas: Amazon confirmed buying the 8,000-acre GW Ranch site in Pecos County and intends to buy on-site generation from developer Pacifico; the air permit covers up to 7.65 GW of gas (35 turbines) plus 1.8 GW of batteries and 750 MW of solar; developer targets first power in early 2027, 1 GW in 2028 and 5+ GW by 2031 — [Data Center Dynamics](https://www.datacenterdynamics.com/en/news/amazon-acquires-8000-acre-site-in-pecos-texas-for-natural-gas-powered-behind-the-meter-data-center-report/); [Cleanview](https://newsletter.cleanview.co/p/scoop-amazon-is-behind-one-of-the)
- Pennsylvania: at least $20B committed [older, June 2025] at Salem Township (beside the Susquehanna nuclear plant) and Falls Township; trackers list both as under construction [secondary] — [SAVRN](https://savrn.com/data-center-capital-atlas/company/amazon)
- Pennsylvania, Homer City: AWS plans a 36-building campus relying on a new 4.5 GW gas plant built by a separate developer; first phase was scheduled to start in December 2026 [single-source] — [Tech Edition](https://www.techedt.com/aws-plans-36-building-data-centre-campus-in-pennsylvania-powered-by-natural-gas)
- North Carolina: $10B Richmond County campus [older, June 2025]; permits for the Hamlet site reportedly issued in late August 2026 [secondary] — [SAVRN](https://savrn.com/data-center-capital-atlas/north-carolina)
- Virginia: $35B by 2040 [older, 2023]; a $6B King George County campus reached a county agreement in September 2026; trackers list a Louisa County campus as cancelled [unverified] — [SAVRN](https://savrn.com/data-center-capital-atlas/company/amazon)
- Ohio: a 72.9 MW natural-gas fuel-cell installation at Hilliard [older, October 2025] — [Enki AI](https://enkiai.com/fuel-cells/aws-fuel-cell-strategy-2025-powering-the-ai-revolution/)

International
- Germany and EU: the AWS European Sovereign Cloud reached general availability on January 15, 2026 in Brandenburg, with €7.8B committed and sovereign Local Zones planned in Belgium, the Netherlands and Portugal — [Amazon press release](https://press.aboutamazon.com/aws/2026/1/aws-launches-aws-european-sovereign-cloud-and-announces-expansion-across-europe)
- October 24, 2026: AWS ran an exercise showing the sovereign region can operate with no dependency outside the EU — [AWS Security Blog](https://aws.amazon.com/de/blogs/security/inside-a-successful-aws-european-sovereign-cloud-exercise-to-demonstrate-independent-operation/)
- Saudi Arabia: first AWS region was "on track" for December 2026 (opening not confirmed); the AI Zone with Humain targets up to 50 MW by 2028 within a $5.3B commitment — [PPC Land](https://ppc.land/aws-commits-5-3-billion-50mw-capacity-to-saudi-ai-zone-by-2028/); [TechAfrica News](https://techafricanews.com/2026/09/01/aws-first-saudi-arabia-cloud-region-december-2026/)
- [secondary] India: $13B for Mumbai and Hyderabad announced June 25, 2026, inside a $48B all-Amazon pledge through 2030 — [MLQ](https://mlq.ai/news/amazon-commits-13b-to-expand-aws-data-centers-in-mumbai-and-hyderabad/)
- Australia: AU$20B over 2025–2029 [older, June 2025] — [Prime Minister of Australia](https://www.pm.gov.au/media/amazon-data-centre-investment-australia)
- South Korea: at least $5B by 2031 [older, October 2025], plus a $4B joint project with SK Group in Ulsan [older, June 2025] — [Tekedia](https://www.tekedia.com/amazon-web-services-to-invest-5bn-in-south-korea-as-ai-boom-spurs-global-infrastructure-race/)
- Gulf: the Bahrain region and one UAE zone were lost to drone strikes in March 2026 (see section 9).

### Inferences
- The power dates attached to the newest campuses are late: NIPSCO gas in 2030, GW Ranch scaling 2028–2031, the Calvert Cliffs uprate 2030–2032. The capacity that determines 2027 revenue is therefore mostly at sites announced in 2024–2025 and already energised or under construction.
- AWS is moving toward owning or contracting generation next to the campus (Indiana, Texas, Homer City), which trades grid-queue risk for turbine-supply, gas-pipeline and emissions-permit risk.
- International AI capacity is small next to the US build. The Saudi AI Zone is 50 MW by 2028 against multi-gigawatt US campuses.

### Gaps
- No primary confirmation of energisation dates or megawatts live for Mississippi, North Carolina, Pennsylvania, Georgia or Virginia campuses.
- Georgia ($11B, January 2025) and Japan: no 2026 status found.
- Whether the Saudi region opened in December 2026 is unconfirmed.
- The Louisa County, Virginia cancellation and the Rainier "pause" claim are unverified.

## 3. Energy sourcing and the 2027 outlook for US power availability

### Takeaway
Amazon holds about 4.5 GW of contracts at existing nuclear plants (Talen, Constellation, Vistra; two of the three signed in H2 2026) and is building gigawatt-scale gas, but new nuclear is a 2030s story and its first small-reactor permit filing slipped to 2027. For 2027 the US grid picture is tightening where AWS is most concentrated: PJM's capacity shortfall more than doubled to 16.3 GW, the operator warns of controlled outages in Northern Virginia from summer 2027, and turbines and transformers are sold out for years.

### Cited Findings

Amazon's nuclear contracts
- Talen (Susquehanna, Pennsylvania): contract expanded to 1,920 MW through 2042 [older; one source dates the $18B expansion to June 2026, others to June 2025]; the arrangement moved from behind-the-meter to front-of-the-meter delivery in April 2026 — [Talen 8-K, February 2026](https://www.sec.gov/Archives/edgar/data/1622536/000162253626000014/a20260226q42025earningsrel.htm); [Talen 10-Q](https://www.sec.gov/Archives/edgar/data/0001622536/000162253626000066/tln-20260630.htm)
- Constellation (Calvert Cliffs, Maryland), September 30, 2026: 20-year, 690 MW agreement including a 190 MW uprate due 2030–2032, plus a retail supply deal across PJM; Constellation will invest over $3B. Amazon withdrew its data-centre proposal at the site — [Constellation](https://investors.constellationenergy.com/news-releases/news-release-details/constellation-and-amazon-announce-20-year-power-purchase)
- Vistra (Beaver Valley, Pennsylvania), December 2026 (exact date unconfirmed): 20-year purchase of about 1,872 MW of existing output; Amazon funds early development of up to 12 small modular reactors (about 960 MW) with no obligation to buy unless feasible — [Global Data Center Hub](https://www.globaldatacenterhub.com/p/amazon-vistra-beaver-valley-nuclear-deal); [Motley Fool](https://fool.com/investing/2026/12/30/amazon-just-signed-up-for-20-years-of-nuclear-power)
- X-energy and Energy Northwest (Cascade, Washington): four Xe-100 units (320 MW) with an option for 12 (960 MW); X-energy's CEO said in August 2026 that the construction-permit application is now expected in H1 2027, later than the end-2026 target — [Nuclear Engineering International](https://www.neimagazine.com/news/amazon-backed-smr-progresses/)
- Dominion (North Anna, Virginia): still a memorandum of understanding for about 300 MW, with no power purchase agreement [secondary] — [SMR Brief](https://www.smrbrief.com/p/why-big-tech-companies-are-betting)

Gas and on-site generation (Amazon)
- See section 2: NIPSCO GenCo 2.6 GW gas (2030), GW Ranch up to 7.65 GW permitted, Homer City 4.5 GW, Hilliard fuel cells.
- August 2026: coverage of GW Ranch raised concern that it could be the most polluting power plant in the US — [GV Wire](https://gvwire.com/2026/08/08/new-amazon-data-center-stokes-worry-it-would-be-the-most-polluting-power-plant-in-the-us/)

PJM (the grid serving Virginia, Pennsylvania, Ohio, Maryland and northern Indiana)
- December 22, 2026: the 2029/2030 capacity auction cleared at the $337.83/MW-day cap and fell 16,313 MW short of the reliability requirement, more than twice the prior two shortfalls (about 6,500 MW and 6,831 MW). Reserve margin was 7.1–8.0% against a 20.4% target. Only 1,344 MW of new generation and uprates cleared. Cost: $16.2B — [PJM auction report](https://www.pjm.com/-/media/DotCom/markets-ops/rpm/rpm-auction-info/2029-2030/2029-2030-bra-results-report.pdf); [MGrid](https://mgrid.org/2026/12/22/pjms-2029-2030-capacity-auction-clears-at-the-337-83-cap-and-falls-16313-mw-short-of-its-reliability-requirement/)
- 2028/2029 auction: cleared at the $325 cap, 6,831 MW short of a 156,013 MW requirement, cost $16.4B; the market monitor attributes $6.3B (38%) to data centres and says prices would have been $554.72 without the cap — [OilPrice](https://oilprice.com/Energy/Energy-General/PJM-Auction-Comes-Up-68-Gigawatts-Short-As-Data-Centers-Devour-Power.html)
- December 2026: PJM warned that controlled outages could emerge "as early as the summer of 2027" in its most constrained areas (Maryland, Washington DC, Northern Virginia) and wants authority to curtail data centres before households; Dominion is building the ability to shed data-centre load remotely within five minutes — [T&D World](https://www.tdworld.com/policy/news/55426460/reliability-crossroads-pjm-warns-load-shedding-risks-from-data-centers-could-emerge-in-2027-13-state-ferc-complaint-seeks-grid-control); [TED Magazine](https://tedmag.com/pjm-warns-of-outages-by-2027-as-data-centers-strain-grid/)
- Same coverage: PJM's January 2026 forecast had lowered the summer 2027 peak to 160,451 MW (down 3,735 MW, 2.3%) — [TED Magazine](https://tedmag.com/pjm-warns-of-outages-by-2027-as-data-centers-strain-grid/)
- Backstop procurement: PJM filed a one-off auction for the 6.8 GW shortfall; FERC accepted and suspended it on September 29, 2026; PJM refiled on October 29 with a bid window opening March 1, 2027, results May 10, 2027, and costs allocated to large-load growth since summer 2026. FERC rejected PJM's separate large-load curtailment plan — [Utility Dive](https://www.utilitydive.com/news/pjm-backstop-capacity-auction-ferc-data-centers/826792/); [The Duck Curve](https://theduckcurve.com/posts/pjm-refiles-reliability-backstop-procurement-er27-330)
- PJM's chief operating officer said large customers signing deals with existing plants leaves less capacity for the auction and violates the spirit of the White House pledge [secondary] — [Longbridge](https://longbridge.com/en/news/310054304)

Federal rules
- FERC co-location: December 2025 order found PJM's tariff unjust and unreasonable; compliance orders followed on April 16, 2026 and December 17, 2026, the last reportedly capping legacy behind-the-meter netting at 50 MW per location. In June 2026 FERC issued show-cause orders to all six organised markets. No final federal large-load interconnection rule exists — [FERC fact sheet](https://www.ferc.gov/news-events/news/fact-sheet-ferc-directs-nations-largest-grid-operator-create-new-rules-embrace); [Project Fifty4](https://projectfifty4.com/ferc-large-load-interconnection-rules-2026/)
- March 4, 2026: Amazon and six others (Google, Meta, Microsoft, OpenAI, Oracle, xAI) signed the voluntary White House Ratepayer Protection Pledge to "build, bring, or buy" all the energy their data centres need — [White House](https://www.whitehouse.gov/fact-sheets/2026/03/fact-sheet-president-donald-j-trump-advances-energy-affordability-with-the-ratepayer-protection-pledge/)
- December 3, 2026: the Bipartisan American Affordability and Jobs Act was signed (Senate 62–33, House 249–176). It bars utilities from passing the incremental cost of serving "new computational load sites" to existing customers and requires financial assurances before grid upgrades; FERC must propose a rule by about March 3, 2027. Grid Strategies estimates data centres will pay about $55B toward transmission over a decade, $35B more than under prior policy [secondary reporting; check the statute] — [KFYR](https://www.kfyrtv.com/2026/12/02/congress-passes-bill-aimed-lowering-housing-electricity-costs-requiring-data-centers-pay-their-share/); [Latin Times](https://www.latintimes.com/data-centers-must-pay-grid-upgrades-under-new-permitting-law-will-it-lower-your-electric-bill-603359)

Texas (ERCOT)
- Large-load queue: 63 GW (December 2024), 410 GW (March 2026), about 474 GW (June 2026, about 90% data centres), against an all-time system peak of about 91 GW (July 2026). Only about 8.9 GW had approval to energise in June 2026 — [ERCOT](https://www.ercot.com/files/docs/2026/08/19/ERCOTPanel1DataCenters.pdf); [LoadAtlas](https://theloadatlas.com/power/ercot-large-load-queue/)
- August 3, 2026: Governor Abbott froze approvals for new data-centre grid connections pending an audit, then extended the pause to environmental permits — [Texas Tribune](https://www.texastribune.org/2026/08/03/texas-data-center-project-audit-greg-abbott/); [DLA Piper](https://www.dlapiper.com/en-us/insights/publications/2026/09/governor-abbott-expands-data-center-permitting-pause)
- November–December 2026: permit reviews resumed in November; a December 10 verification reportedly kept 344 loads (about 180 GW) in the first batch study and disqualified 18 (about 11.2 GW) [secondary] — [Data Center Feed](https://datacenterfeed.com/article/texas-data-center-queue-december-limbo-ercot-batch-zero-november-2026); [Texas Electricity Ratings](https://www.texaselectricityratings.com/blog/abbott-ends-texas-data-center-freeze-permitting-re-started)

Equipment
- Gas turbines: GE Vernova's backlog plus slot reservations reached 122 GW in Q3 2026, heading to at least 130 GW by year-end; output rises to 24 GW a year in 2028 and 30 GW in 2030. Siemens Energy has 69 GW of backlog plus 26 GW of reservations — [GE Vernova 8-K](https://www.sec.gov/Archives/edgar/data/0001996810/000199681026000162/gev3q2026form8-k10282026.pdf); [POWER Magazine](https://www.powermag.com/ansaldo-us-gas-turbine-market-equipment-crunch/)
- The three large turbine makers are described as sold out past 2030 — [Latitude Media](https://www.latitudemedia.com/news/the-new-landscape-for-gas-turbines/)
- SemiAnalysis tracks 75 GW of firm behind-the-meter orders, about 20 GW placed in Q2 2026 alone — [SemiAnalysis](https://newsletter.semianalysis.com/p/what-is-so-hard-about-behind-the)
- Transformers: large power transformer lead times exceeded 160 weeks by Q1 2026 (Wood Mackenzie via Reuters, July 9, 2026); an April 20, 2026 Defense Production Act determination called US capacity "dangerously limited" [secondary] — [Inside the Datacenter](https://insidethedatacenter.com/articles/transformer-shortage/)
- UBS cites transformers at up to 210 weeks and grid connections beyond four years — [Proactive](https://www.proactiveinvestors.com/companies/news/1099379/ubs-says-power-supply-can-meet-ai-chip-demand-through-2030-if-early-stage-projects-are-completed-1099379.html)

Forecasts for 2027
- Morgan Stanley (autumn 2026): cumulative US data-centre power shortfall of about 5 GW in 2026, 12 GW in 2027 and 33 GW in 2028 at the midpoint, net of on-site solutions — [Yahoo Finance](https://finance.yahoo.com/energy/articles/morgan-stanley-raises-us-data-134656211.html)
- Goldman Sachs (November 24–25, 2026): US data-centre capacity additions of 18 GW in 2026, 28 GW in 2027 and 52 GW in 2028 [secondary] — [PIQ Markets](https://piqmarkets.com/story/goldman-sachs-sees-us-data-center-growth-intact-despite-opposition)
- UBS: chips shipped in 2027 need about 57 GW but only 38 GW of powered sites are confirmed; 2028 is 76 GW against 50 GW — [Proactive](https://www.proactiveinvestors.co.uk/a/3d0188a6/ubs-says-there-is-just-enough-power-for-the-ai-chip-boom-but-only-if-alm)
- NERC: summer peak demand forecast up about 224 GW over ten years, mostly data centres; elevated risk in some areas in 2027; but PJM and ERCOT near-term forecasts were lowered because of data-centre delays and cancellations — [POWER Magazine](https://www.powermag.com/nerc-warns-long-term-grid-reliability-risks-mounting-from-surging-demand-lagging-resources/); [NERC](https://prod.nerc.com/globalassets/our-work/assessments/nerc_ltra_2025.pdf)

Electricity prices
- US residential prices rose 6.8% in January–August 2026 to 18.19 cents/kWh (EIA) — [KRDO/Stacker](https://krdo.com/stacker-business-economy/2026/11/09/how-data-center-demand-is-reshaping-electricity-costs-across-the-us/)
- Edison Electric Institute reportedly counted 24 states with an approved large-load tariff by July 2026, plus six pending [secondary; figure relayed in search summaries] — [Edison Electric Institute](https://www.eei.org/-/media/Project/EEI/Documents/Issues%20and%20Policy/List%20of%20Large%20Customer%20Projects%20and%20Tariffs)
- Lawrence Berkeley's December 2026 literature review notes an EPRI finding that recent price increases stem mainly from regional costs (grid hardening, wildfire, fuel), while data-centre clusters raised local wholesale prices by up to 20% through congestion — [Lawrence Berkeley National Laboratory](https://eta-publications.lbl.gov/sites/default/files/2026-11/lbnl_lllreview_122026.pdf)

### Inferences
- Amazon's nuclear deals in 2026 bought existing output and retail supply (about 4.5 GW across three plants), which shifts who gets scarce power but adds almost no new supply before 2030. PJM's criticism of exactly this practice means further such deals carry political cost.
- New supply for 2027 has to come from gas and from sites already in the queue. With turbine makers sold out past 2030, companies holding slots or permits (Amazon via NIPSCO and Pacifico) have an advantage that late movers cannot buy.
- UBS's 19 GW gap for 2027 (57 GW needed, 38 GW confirmed) and Morgan Stanley's 12 GW imply that a meaningful share of chips shipped industry-wide in 2027 will wait for power. The October 2026 report of AWS racks in warehouses is consistent with that already happening.
- The new federal law and the PJM backstop both move cost to large loads. For AWS this raises the cost of power in 2027–2029 more than it restricts access, but the FERC rule due around March 2027 and the PJM auction results on May 10, 2027 are dated events that will set terms.
- Northern Virginia is where the risk is most concrete: the tightest grid zone in PJM, a named curtailment risk for summer 2027, and AWS's largest region.

### Gaps
- No source gave megawatts of power actually delivered to AWS sites in 2026 by region.
- The December 17, 2026 FERC order and the federal statute's text were not opened; details come from law-firm and trade summaries.
- The outcome of ERCOT's December 10 audit and the new Texas governor's first actions were not found.
- The Vistra deal's exact date and price are unconfirmed.
- I found no December 2026 NERC long-term assessment; the latest full one was published in January 2026.

## 4. Local and political opposition, state legislation and the November 2026 midterms

### Takeaway
Opposition moved from zoning boards to statehouses and ballots in 2026. Amazon withdrew two Mid-Atlantic projects after local backlash, Texas froze new connections for about three months, and Democrats who campaigned on reining in data centres won the governorships of Texas, Ohio and Georgia. The likely 2027 effect is higher connection costs and slower approvals rather than outright bans, plus a hostile Congress from January 2027.

### Cited Findings

Midterms and federal politics
- November 3, 2026: Democrats flipped governorships in Texas (Gina Hinojosa defeated Greg Abbott), Ohio (Amy Acton defeated Vivek Ramaswamy) and Georgia (Keisha Lance Bottoms), plus Alaska, Iowa and Nevada — [Wikipedia](https://en.wikipedia.org/wiki/2026_United_States_gubernatorial_elections)
- All three campaigned on pausing or reining in data centres; Democrats also won control of Georgia's elected Public Service Commission for the first time in 30 years. With legislatures split or opposed, analysts expect tighter utility-commission terms (separate rates, minimum payments, collateral) rather than bans. Reported Texas margins differ (57–41 unofficial versus about 52.8–45.6) — [ABC15/Scripps](https://www.abc15.com/politics/america-votes/voters-elected-governors-to-curb-data-centers-lowering-bills-for-gas-and-groceries-is-harder); [Rabobank](https://www.rabobank.com/knowledge/d011563709-the-us-midterm-elections-put-the-states-at-the-forefront-of-data-center-power)
- A March 2026 Gallup survey found 71% of Americans opposed an AI data centre in their area — [ABC15/Scripps](https://www.abc15.com/politics/america-votes/voters-elected-governors-to-curb-data-centers-lowering-bills-for-gas-and-groceries-is-harder)
- December 15, 2026: Senators Warren and Blunt Rochester and Representative Schneider introduced the Tax AI Data Centers Act: $0.10/kWh on facilities of 20 MW or more and $0.20/kWh above 500 MW, estimated at $440B over ten years. Democrats take control of Congress in January 2027; veto risk remains — [Bloomberg](https://www.bloomberg.com/news/articles/2026-12-15/ai-data-center-tax-pushed-by-progressive-moderate-democrats); [Yahoo Finance](https://finance.yahoo.com/economy/policy/articles/democratic-senators-introduce-bill-tax-215928147.html)
- [secondary] The Nasdaq fell 5.56% on November 5, 2026, attributed partly to fears of slower data-centre building after the Democratic sweep — [Quantral](https://quantral.com/blog/ai-bubble)

Amazon-specific setbacks and responses
- August 2026: Amazon withdrew its proposed campuses (about 2.4 million sq ft) at the Calvert Cliffs nuclear plant in Maryland after opposition; three pro-project county commissioners had lost their June 23 primaries — [WJLA](https://wjla.com/news/local/amazon-abandons-calvert-county-data-centers-after-community-pushes-back)
- October 22, 2026: Amazon withdrew a four-building campus at the former George Washington University site in Ashburn, Loudoun County, under a deal giving the county 25 acres and $5M for housing; the project was valued at $427M — [Washington Post](https://www.washingtonpost.com/dc-md-va/2026/10/22/amazon-wont-build-data-centers-loudoun-county-deal-with-local-leaders/); [Data Center Dynamics](https://www.datacenterdynamics.com/en/news/amazon-withdraws-application-for-data-center-campus-at-gwu-site-in-ashburn-virginia/)
- St. Joseph County, Indiana (home of Project Rainier): the council denied a rezoning for a separate $12–13B data centre 7–2 in December 2025, and in September 2026 advanced a resolution to bar new hyperscale data centres; existing Amazon and Microsoft sites are unaffected — [WNDU](https://www.wndu.com/2025/12/10/st-joseph-county-council-meets-vote-data-center-proposal-new-carlisle/); [WSBT](https://wsbt.com/news/local/council-republicans-introduce-resolution-no-more-new-data-centers-in-st-joseph-county-future-possible-ban-progress-south-bend-regional-chamber-commerce-tax-money-water)
- October 2, 2026: Garman announced "Built Together": more than $1B over five years for host communities, no more non-disclosure agreements with government agencies on new projects, a promise to pay enough for power that local bills do not rise, annual publication of energy and water use, and water-positive operations by 2030 — [The Hill](https://thehill.com/policy/technology/6126145-amazon-investment-data-center-communities-energy-water-costs/); [US News/Reuters](https://www.usnews.com/news/top-news/articles/2026-10-02/amazon-to-invest-1-billion-over-five-years-in-us-data-center-communities)
- Water: Amazon disclosed for the first time that its data centres used about 2.5 billion gallons in 2025 (down 2%), excluding power-plant and construction water; investors filed site-level disclosure resolutions at Amazon, Microsoft and Google in April 2026 — [Yahoo Finance](https://finance.yahoo.com/sectors/technology/articles/amazon-says-data-centers-2-130000972.html)

Moratoria, cancellations and state law
- New York's legislature passed a one-year moratorium on state permits for data centres of 20 MW or more (July 2026; whether it was signed is unclear); Maine's moratorium passed in April 2026 and was vetoed — [DLA Piper](https://www.dlapiper.com/en/insights/publications/2026/07/new-york-state-legislature-passes-first-in-the-nation-data-center-moratorium); [LLM Pulse](https://llmpulse.ai/blog/data-center-moratoriums/)
- Local actions [secondary trackers]: permanent bans in Marshall County, Indiana and Harford County, Maryland (June 2026); the Prince William Digital Gateway in Virginia cancelled July 2, 2026; one tracker counts $136.9B across 18 blocked projects, another 1,655 actions in 47 states — [LLM Pulse](https://llmpulse.ai/blog/data-center-moratoriums/); [Metro Colo Advisory](https://metrocoloadvisory.com/data-center-moratoriums/)
- [single-source] Seattle passed a one-year moratorium on new data-centre construction — [NewsWhite](https://newswhite.com/article/amazon8217s-data-centers-used-25-billion-gallons-of-water-last-year-9pqh)
- Texas: Abbott's August 2026 freeze (section 3); before losing, he planned to make ending data-centre tax breaks a 2027 legislative priority — [Houston Public Media](https://www.houstonpublicmedia.org/articles/technology/2026/08/04/558663/data-centers-texas-governor-greg-abbott-moratorium-special-legislative-session/)
- 2026 state laws on large loads include Oklahoma HB 2992, Nebraska LB 1010, Alabama SB 270 (April 17, 2026) and Florida SB 484; Washington removed a data-centre equipment tax exemption; an NCSL tracker dated December 14, 2026 lists no enacted statewide moratorium [secondary] — [US Lege](https://www.uslege.ai/reports/data-center-energy-legislation)
- Sightline Climate estimated 30–50% of US data-centre capacity planned for 2026 would slip or be cancelled, mainly for lack of electrical equipment and power; a December 2026 update reportedly puts 55% of the 2026–2030 pipeline behind its announced date [single-source for the update] — [TechSpot](https://www.techspot.com/news/111947-nearly-half-us-data-centers-planned-2026-facing.html); [Supply Chain Queen](https://www.supplychainqueen.com/ai-data-center-delays-supply-chain/)

### Inferences
- Amazon's two withdrawals were in the Mid-Atlantic, its most mature and most power-constrained market. Growth is being pushed to "frontier" states (Mississippi, Louisiana, Missouri, Indiana, Texas), several of which now have new governors or county-level resistance of their own.
- "Built Together" and the March pledge show Amazon accepting that it will pay full cost of service. The 2027 question is cost and timing, not whether it can connect at all.
- Texas is the swing state for 2027: the largest queue, a regulator the incoming Democratic governor will reshape through appointments, a legislature in session in 2027, and Amazon's largest off-grid project.
- A Democratic Congress cannot enact a data-centre tax over a veto, but hearings, disclosure demands and state copycat bills are plausible during 2027.

### Gaps
- No source detailed Hinojosa's, Acton's or Bottoms's specific post-election data-centre plans.
- New York's moratorium status (signed or not) is unresolved.
- Tracker counts of blocked projects are inconsistent and not audited.
- I found no evidence on how the Abbott freeze affected specific AWS projects in Texas.

## 5. Chip and component supply: what binds going into 2027

### Takeaway
Leading-edge logic, advanced packaging and high-bandwidth memory are all sold out through 2027, with memory the sharpest shock of 2026 (server DRAM contract prices rose about 90% in one quarter, and Amazon raised capex by $20B largely because of it). For AWS specifically, TSMC wafer allocation limits Trainium, Trainium4 does not arrive until H2 2027, and Nvidia supply is contracted (2 million chips over two years) but can outrun powered space.

### Cited Findings

Foundry and packaging
- TSMC Q3 2026 (October 15, 2026): revenue about $46.7B; C.C. Wei called the gap between demand and supply "still quite big" and saw no sign of slowdown; 2026 capex $60–64B, with 2027 "much higher" (Morgan Stanley estimates $75–80B); Q4 revenue guided to $52.3–54.3B — [Investing.com transcript](https://uk.investing.com/news/stock-market-news/earnings-call-transcript-tsmc-beats-q3-2026-estimates-as-stock-slips-93CH-4911387); [Yahoo Finance transcript](https://finance.yahoo.com/markets/stocks/articles/tsmc-tsm-q3-2026-earnings-155842357.html)
- [secondary] CoWoS packaging capacity: about 75,000 wafers a month at end-2025, 125,000–130,000 at end-2026, and 170,000–200,000 estimated for 2027; backend plants described as sold out through 2027 with 52–78-week lead times; a 10–20% gap is projected to persist into 2027 — [Fusion Worldwide](https://info.fusionww.com/blog/inside-the-ai-bottleneck-cowos-hbm-and-2-3nm-capacity-constraints-through-2027); [Admiral Markets](https://admiralmarkets.com/analytics/traders-blog/tsmc-earnings-q3-2026-preview)
- [secondary] TSMC 3-nanometre wafer starts are reported fully booked through at least Q2 2027 — [Luminix](https://www.useluminix.com/reports/industry-analysis/cowos-advanced-packaging-shortage/source/2)

Memory
- TrendForce: server DRAM contract prices rose about 90% quarter on quarter in Q1 2026, the largest increase on record — [TrendForce](https://www.trendforce.com/presscenter/news/20260202-12911.html)
- TrendForce (July 9, 2026): server DRAM up 13–18% in Q3 2026; several US cloud providers signed multi-year agreements that cap increases, shifting price pressure to buyers without them — [TrendForce](https://www.trendforce.com/presscenter/news/20260709-13140.html)
- TrendForce (September 30, 2026): conventional DRAM up 10–15% in Q4 2026; server DRAM stays undersupplied — [TrendForce](https://www.trendforce.com/presscenter/news/20260930-13258.html)
- [secondary] TrendForce expects DRAM contract increases to narrow to 0–5% a quarter in H2 2027 with no decline that year, and NAND contract prices to fall 0–5% in Q1 2027 — [BenchGecko](https://benchgecko.ai/memory)
- [secondary] Micron (December 17, 2026 call): "sold out of HBM for calendar 2027, with pricing and volumes finalized"; tight supply expected through 2028 — [Shattered.io](https://shattered.io/micron-hbm-memory-sold-out-2027-63-61-billion-quarter-hbm4-dec-22/)
- [secondary] Samsung (October 29, 2026): 2027 HBM supply "already sold out". SK hynix: HBM and other DRAM effectively sold out through 2029 counting orders under discussion, over half of 2027–28 capacity under long-term contracts — [Shattered.io](https://shattered.io/samsung-sells-out-2027-hbm-as-hbm4-sales-triple-supply-crunch-2026/); [BuySellRam](https://www.buysellram.com/blog/when-will-the-memory-shortage-end/)
- Amazon attributed its July 2026 capex increase ($200B to $220B) mainly to memory cost — [Yahoo Finance highlights](https://finance.yahoo.com/markets/stocks/articles/amazon-com-inc-amzn-q2-050224093.html)
- [secondary] A SemiAnalysis-based summary identifies HBM wafer supply, rather than CoWoS, as the binding limit on accelerator output — [The Information Machine](https://theinformationmachine.fyi/threads/great-ai-silicon-shortage/)

Nvidia and merchant silicon
- Nvidia fiscal Q3 2027 (November 17, 2026): revenue $115.8B (+103%); supply and capacity commitments rose to $390B from $279B, mainly multi-year memory purchases; Vera Rubin generated nearly $20B in its first quarter; management said demand exceeds supply [secondary] — [EEFocus](https://global.eefocus.com/article/nvidia-q3-fy2027-earnings-115-8b-revenue-vera-rubin-shipments-and-ceo-transition.html); [Borsite](https://borsite.net/en/nvidia-q3-fiscal-2027-earnings-commitments-kress/)
- November 12, 2026: Jensen Huang resigned as Nvidia CEO; CFO Colette Kress became interim CEO; shares fell about 10% pre-market — [TechCrunch](https://techcrunch.com/2026/11/12/nvidias-jensen-huang-resigns-chipmaker-names-cfo-colette-kress-as-interim-ceo/); [CNBC](https://www.cnbc.com/2026/11/12/nvidia-jensen-huang-ceo-live-updates.html)
- Broadcom fiscal Q4 2026 (December 9, 2026): revenue $35.44B (+97%); AI semiconductor revenue $22.3B (+245%); next-quarter AI revenue guided to $26.0B — [CNBC](https://www.cnbc.com/2026/12/09/broadcom-avgo-q4-2026-earnings-report.html); [Broadcom](https://investors.broadcom.com/news-releases/news-release-details/broadcom-inc-announces-fourth-quarter-and-fiscal-year-2026)

Amazon's own silicon
- Trainium3 is nearly fully subscribed; Trainium4 will not be available until H2 2027 and was reported pre-tape-out at re:Invent 2026; first Trainium sales outside AWS are planned for late 2027 — [RCR Tech](https://rcrtech.com/semiconductor-news/amazon-may-sell-trainium-outside-aws/); [The Register via Kiosk News](https://kiosknews.app/article/a3e9249a548758c9)
- Most Amazon Bedrock workloads run on Trainium (Q3 2026 call) — [Yahoo Finance transcript](https://finance.yahoo.com/markets/stocks/articles/amazon-amzn-q3-2026-earnings-164601177.html)
- [secondary] Trainium revenue commitments exceeded $225B as of the Q1 2026 call — [TIKR](https://www.tikr.com/blog/amazon-beat-q1-2026-earnings-on-every-line-the-bigger-story-is-the-chip-business-inside-aws)

Peers (for comparison)
- [secondary] Microsoft trimmed its calendar-2026 capex forecast to about $170B from $175B after Q3. Search summaries attribute this to its CFO saying delays at third-party AI-chip suppliers push some capacity into H1 2027; I could not confirm which page carries that quote — [ValueAdd VC](https://valueaddvc.com/blog/big-tech-ai-capex-in-2025-microsoft-google-meta-amazon-and-the-spending-race)
- [secondary] Sundar Pichai: "We are capacity constrained on a daily basis"; finding compute for 2027 today is "incredibly difficult" — [Shattered.io](https://shattered.io/pichai-compute-shortage-capacity-constrained-2027-2026/)

Optics and cooling
- August 6, 2026: indium phosphide (the laser material in optical transceivers) emerged as a bottleneck; Lumentum's CEO said its supply gap now exceeds DRAM's and NAND's, with capacity about 30% below customer requests — [TrendForce](https://www.trendforce.com/news/2026/08/06/news-inp-shortage-emerges-as-ai-optical-interconnect-bottleneck/)
- Nvidia invested $2B each in Lumentum and Coherent on March 2, 2026 to lock up laser supply; LightCounting moved its expected relief from mid-2026 to mid-2027 [secondary] — [Tech Times](https://www.techtimes.com/articles/317281/20260527/ai-data-center-optical-component-shortage-nvidias-4b-laser-lockup-pushes-rivals-past-2027.htm)
- Liquid cooling: coolant distribution unit lead times run 16–24 weeks (one source says 48 weeks for the largest units); Dell'Oro reportedly sees demand at several times supply [secondary, sources disagree] — [The Cooling Report](https://thecoolingreport.com/intel/data-center-cooling-supply-chain-guide-2026.html); [Bedrock Capital Research](https://www.bedrockcapitalresearch.com/p/ai-s-next-bottleneck-isn-t-the-gpu-it-s-the-cooling-loop)

### Inferences
- Ranking for 2027: (1) HBM and leading-edge wafers set the ceiling on accelerator units; (2) for AWS's own chips the limiter is TSMC allocation, and the Trainium3-to-Trainium4 gap means most of 2027's Trainium capacity is Trainium3; (3) optics and cooling are schedule risks rather than hard caps.
- Memory moved from a volume problem to a cost problem for hyperscalers with long-term agreements. Price increases are decelerating (90%, then 13–18%, then 10–15%, heading to 0–5%), so 2027 capex inflation from memory should be smaller than 2026's, though prices are not forecast to fall.
- Nvidia's $390B of supply commitments, mostly memory, means Nvidia has pre-empted a large share of 2027 HBM. That favours buyers of Nvidia systems and makes memory for custom chips (Trainium) a point to watch.
- Chip supply and powered capacity are now mismatched in both directions across the industry: Microsoft cites chip delays, Amazon reportedly has racks waiting on power.

### Gaps
- No primary statement of how many Trainium3 units or gigawatts TSMC allocation supports in 2027.
- No Broadcom or TSMC quote on 2027 supply-demand balance beyond "tight"; CoWoS figures are third-party estimates.
- Whether AWS holds long-term memory agreements, and on what terms, is not disclosed.
- The effect of Nvidia's leadership change on allocation or roadmap is unknown.

## 6. Tariffs and trade policy affecting data-centre equipment in 2026

### Takeaway
Tariffs were a secondary constraint in 2026 because the 25% chip tariff exempts US data centres, and the Supreme Court struck down the emergency-powers tariffs in February. The exposure for 2027 is a policy reversal on that exemption plus continuing metal tariffs that feed into transformer, switchgear and construction costs.

### Cited Findings
- January 14–15, 2026: a Section 232 proclamation imposed a 25% tariff on certain advanced chips and derivative products, with an exemption for products destined for US data centres; a review of the data-centre treatment was set for July 1, 2026 — [GHY International](https://www.ghy.com/trade-compliance/us-25-percent-tariff-semiconductors-section-232/)
- The trade group CCIA estimates that applying chip and server tariffs to data centres would cost about $180B a year (advocacy estimate; assumes the exemption is removed) — [CCIA](https://ccianet.org/articles/applying-semiconductor-and-server-tariffs-to-data-centers-under-section-232-or-section-301-would-now-cost-the-u-s-about-180-billion-a-year/)
- February 20, 2026: the Supreme Court ruled 6–3 that the International Emergency Economic Powers Act does not authorise tariffs; the White House imposed a 10% global tariff under Section 122 from February 24 — [Global Trade Alert](https://globaltradealert.org/blog/from-ieepa-to-section-122)
- The Section 122 tariff expired on July 24, 2026 and was followed by Section 301 tariffs (reported at 10% for 17 economies and 12.5% for most others, including China); Section 232 tariffs on steel, aluminium and copper remain in force — [American Bar Association](https://www.americanbar.org/groups/public_contract_law/resources/procurement-lawyer/2026-fall/ieepa-tariffs-struck-down-replacement-tariffs-expired/); [Thomson Reuters](https://tax.thomsonreuters.com/blog/after-ieepa-which-tariff-authorities-does-the-u-s-government-still-have-and-what-global-manufacturers-need-to-know/)

### Inferences
- For AWS in 2026, tariffs raised the cost of electrical and structural inputs (metals) more than of servers. Memory prices, not tariffs, drove the capex revision.
- The data-centre exemption is a discretionary policy. Its removal is a low-probability, high-cost risk for 2027, and the CCIA figure gives the order of magnitude.

### Gaps
- The outcome of the July 1, 2026 review of the data-centre exemption was not found.
- No source quantified tariff cost for transformers, switchgear or Taiwan-built servers specifically, and Amazon has not disclosed a tariff impact on capex.

## 7. Financing the build-out

### Takeaway
Amazon crossed from self-funding to debt-funding in 2026: trailing free cash flow went to negative $42.4B, long-term debt rose by about $107B in nine months, and it arranged an $80B equipment-secured facility for 2027. Credit markets stayed open to the top-rated hyperscalers but repriced weaker borrowers sharply in Q4 2026 (Oracle, CoreWeave, project bonds), while rates rose, so 2027's larger capex will be funded at higher cost and under closer scrutiny.

### Cited Findings

Amazon
- Q3 2026 10-Q: long-term debt rose from $65.6B (December 31, 2025) to $173.1B (September 30, 2026); trailing-12-month free cash flow was negative $42.4B against positive $14.8B a year earlier; debt proceeds were $135.8B in the first nine months of 2026 against $7.9B a year earlier — [Amazon 10-Q](https://www.sec.gov/Archives/edgar/data/0001018724/000101872426000040/amzn-20260930.htm)
- Same filing: total commitments of $883.6B, including about $164.9B of leases signed but not yet commenced (up from $137.2B at June 30) — [Amazon 10-Q](https://www.sec.gov/Archives/edgar/data/0001018724/000101872426000040/amzn-20260930.htm)
- October 30, 2026: the 10-Q disclosed a new secured facility of up to about $80B for technology-infrastructure purchases, drawable from early 2027 to Q3 2028, with lenders taking security over the equipment — [Bloomberg](https://www.bloomberg.com/news/articles/2026-10-30/amazon-taps-80-billion-supplier-loan-facility-to-help-fund-ai); [The Next Web](https://thenextweb.com/news/amazon-80b-supplier-loan-facility-ai-hardware)
- Bonds in 2026: a March dollar deal plus €14.5B; about CHF 2.8B in May; a June Canadian-dollar deal [single-source on size]; $25B in eight tranches on July 7, when Amazon told banks it would not borrow again in 2026; then a first sterling deal of £4.25B on September 9. Tallies put 2026 bond issuance near $98B — [CNBC](https://www.cnbc.com/2026/07/07/amazon-bond-sale-ai-debt.html); [Manila Times/Reuters](https://www.manilatimes.net/2026/09/11/business/foreign-business/amazon-raises-almost-6b-in-first-sterling-bond-sale/2422865)
- Demand cooled: the March dollar sale was 3.4 times covered, the July sale 1.6 times [secondary] — [The Next Web](https://thenextweb.com/news/amazon-25-billion-bond-sale-ai)
- Strategic investments compete for the same cash: $50B into OpenAI, paid as $15B in Q1, $13.7B in Q2 and $21.3B after June 30 [secondary] — [The Source Code](https://www.the-sourcecode.com/business-tech/amazon-openai-investment-aws-100-billion-commitment)
- April 2026: a further $5B into Anthropic, with up to $20B more possible [secondary] — [Converge Digest](https://convergedigest.com/anthropic-secures-5-gw-of-ai-compute-in-expanded-100b-aws-deal/)
- Depreciation policy: Amazon's 2025 10-K lists servers and networking equipment at five to six years; a subset was shortened from six to five years from January 1, 2025, citing the pace of AI development — [Amazon 10-K](https://www.sec.gov/Archives/edgar/data/1018724/000101872426000004/amzn-20251231.htm)

Hyperscalers and the market
- 2026 capex guidance: Amazon about $220B, Alphabet $195–205B, Microsoft about $170B, Meta $135–145B, a combined $720–740B; adding Oracle lifts it to about $835B [secondary] — [TMT Finance](https://www.tmtfinance.com/intel/2026-hyperscaler-capex-tops-us700bn-analysis); [Yield Theory](https://www.yieldtheory.app/research/hyperscaler-ai-capex-tracker-2026)
- 2027: Goldman Sachs sees big-tech capex near $1.14T; an S&P Global six-company model has $1.3T [secondary] — [Luminix](https://www.useluminix.com/reports/industry-analysis/ai-capex-2027-what-is-committed/source/0)
- Bond supply: Amazon, Alphabet, Meta, Microsoft and Oracle issued about $279B by early December 2026; total AI-related debt issuance exceeded $500B; issuance slowed in November–December as spreads widened; Goldman projects $400–420B of hyperscaler issuance in 2027 [secondary] — [Crypto Briefing](https://cryptobriefing.com/hyperscaler-ai-bond-issuance-stalls/)
- Spread moves over three months to early December 2026 (Reuters/LSEG data, relayed): data-centre project bonds +118 basis points (median), big cloud companies +18 (Amazon, Alphabet, Meta, Microsoft +15), chipmakers +30, Oracle +178, CoreWeave unsecured +557 to a yield near 17.5% — [Political.org](https://political.org/2026/12/01/ai-debt-selloff-splits-market-as-data-center-and-neocloud-bonds-reprice-far-more-sharply-than-big-tech-debt/); [TokenPost](https://www.tokenpost.com/news/investing/66847)
- Off-balance-sheet: Moody's-based data puts hyperscaler lease commitments held off balance sheet at $662B; Meta's Hyperion campus used a roughly $27B special-purpose vehicle; Morgan Stanley estimated $1.5T of external financing needed through 2028, up to $800B from private credit; the BIS calls these structures "shadow borrowing" [secondary] — [Luminix](https://www.useluminix.com/reports/industry-analysis/who-is-financing-the-ai-buildout)

Stress points
- Oracle: S&P cut it to BBB- on July 9, 2026 [secondary]; five-year credit default swaps passed 400 basis points in December 2026, a record; fiscal Q2 free cash flow was negative $24.4B on about $31B of capex; about half of its $638B backlog is OpenAI — [CNBC](https://www.cnbc.com/2026/10/19/oracle-debt-faces-an-ai-stress-test-why-some-investors-arent-worried-.html); [The Outpost](https://theoutpost.ai/news-story/oracle-finished-its-flagship-ai-campus-early-paying-for-it-is-the-harder-part-35167/); [Tekedia](https://www.tekedia.com/oracle-backlog-falls-to-638bn-as-ai-chip-rules-disrupt-contracts-despite-42bn-in-new-deals/)
- JPMorgan met reduced demand syndicating a roughly $38B Stargate loan — [AOL](https://www.aol.com/articles/wall-street-losing-appetite-oracles-101501931.html)
- OpenAI reportedly burned $13.5B in one quarter, missed internal Q4 targets and cut a fundraising target from $30B to at most $20B [secondary] — [Yahoo Finance](https://finance.yahoo.com/markets/stocks/articles/bad-news-oracle-openai-must-170602551.html)
- CoreWeave: recourse debt $41.6B at September 30, 2026 (from $20.7B at end-2025), average cost of debt 7.9%; it still closed a $4.3B investment-grade facility on December 14, 2026 and raised 2026 capex guidance to $37–39B — [CoreWeave 10-Q](https://www.sec.gov/Archives/edgar/data/0001769628/000176962826000465/crwv-20260930.htm); [CoreWeave 8-K](https://www.sec.gov/Archives/edgar/data/0001769628/000176962826000496/ex991ddtl45.htm)
- February 2026: a $4B Blue Owl financing for a CoreWeave-leased Pennsylvania site reportedly failed on CoreWeave's B+ rating; Blue Owl denied it — [Investing.com](https://www.investing.com/news/stock-market-news/coreweaves-b-rating-leads-to-blue-owls-failed-4bn-data-center-financing-4517459); [Bisnow](https://www.bisnow.com/news/national/data-center-capital-markets/blue-owl-denies-report-that-4b-coreweave-project-faces-financing-challenges-133333)
- Macro: the Fed raised rates to 4.00–4.25% on December 9, 2026 (12–0), with the median end-2027 projection at 4.6%; the 10-year Treasury yield peaked at 5.31% on October 5 and was about 5.08% on December 30 [secondary] — [FactIQ](https://www.factiq.com/updates/us-rates-december-2026-fed-hike-lifts-policy-range-to-4-00-4-25-as-long-yields-1967); [Mariemont Capital](https://mariemontcapital.com/fed-rate-decision-december-2026/)
- The useful-life debate: hyperscalers depreciate AI servers over five to six years; Michael Burry argues true life is two to three years and that industry profit is overstated by about $176B over 2026–2028 [secondary; unverified figure] — [Luminix](https://www.useluminix.com/reports/industry-analysis/gpu-depreciation-debate)

### Inferences
- Amazon's financing mix shifted within one year from operating cash flow, to record unsecured bonds, to equipment-secured borrowing. The $80B facility (available from early 2027) and Garman's "capital constrained" comment both point to funding, not only physics, pacing 2027.
- Arithmetic: long-term debt rose about $107.5B in nine months, and free cash flow swung by about $57B year on year. If 2027 capex is "meaningfully more" than $220B, 2027 external funding needs are plausibly larger than 2026's roughly $100B of bonds unless operating cash flow rises sharply.
- The market is differentiating rather than closing. Amazon's spread widened about 15 basis points while CoreWeave's widened 557. That favours AWS relative to neoclouds and Oracle in the contest for capacity, and may send demand to AWS if weaker builders stall.
- AWS's largest customers are themselves the credit question. OpenAI ($138B contracted with AWS) reportedly missed targets, so backlog quality, not only backlog size, matters for 2027.
- Amazon has already shortened some server lives once. A further shortening would hit AWS margins directly, and the 2027 mix shift from Trainium2 and older GPUs to Trainium3 and Rubin makes the question live.

### Gaps
- Amazon's exact 2026 bond total and the March dollar tranche size were not confirmed from filings.
- How much of the $164.9B of uncommenced leases is data centres versus equipment is not broken out.
- No confirmed S&P or Moody's action on Amazon; a reported S&P "warning" on Meta in December 2026 was not verified.
- No 2026 totals found for data-centre asset-backed or mortgage-backed issuance.
- Amazon has given no numeric 2027 capex guide.

## 8. Evidence on utilisation: full, tight or overbuilt?

### Takeaway
As of late 2026 there is no evidence of idle powered capacity at hyperscale: vacancy is at record lows, capacity under construction is 95% pre-committed, and list prices for current GPUs rose through 2026. The cracks are elsewhere: chips waiting on power, a split in December between falling traded prices and rising list prices for older GPUs, and demand concentrated in a few AI labs with strained finances.

### Cited Findings
- CBRE, H1 2026: primary-market vacancy 1.4%, a record low (1.6% a year earlier); Northern Virginia 0.2%; 7,481 MW under construction in eight primary markets — [Exchange/Construction](https://exchange.construction/news/cbre-north-america-data-center-h1-2026-vacancy-record-construction/)
- JLL, H1 2026: North American vacancy about 1%; 66 GW under construction, 95% pre-committed; record absorption of 25 GW, double a year earlier; frontier markets are 77% of the pipeline; hyperscalers are 59% of demand — [Yahoo Finance](https://finance.yahoo.com/real-estate/articles/data-center-demand-doubles-frontier-174107729.html)
- GPU list prices rose over 2026: median on-demand H100 from $2.99 to $3.67 an hour and B200 from $5.45 to $8.50 between December 2025 and mid-December 2026; CoreWeave raised list prices 29–117% on December 1, 2026 [secondary] — [Barrack AI](https://blog.barrack.ai/gpu-rental-price-indexes-ornn-silicon-data-december-2026/)
- But traded prices fell in December: Ornn's transaction-based H100 index was $2.52 on December 18 (down 19.5% in the month) and $2.66 on December 26, while Silicon Data's index read $3.19; no cause was given, and one commentary links it to Rubin shipping [secondary] — [Barrack AI](https://blog.barrack.ai/gpu-rental-price-indexes-ornn-silicon-data-december-2026/); [Beri.net](https://www.beri.net/article/gpu-rental-prices-december-2026-ornn-b200-h100-down-12-percent-silicon-data-list-prices-up-neocloud-reservation-repricing-checklist)
- AWS raised reserved-GPU prices twice in 2026 (about 15% and 20%) — [The Register](https://www.theregister.com/2026/01/05/aws_price_increase/)
- Amazon says it monetises capacity as fast as it is installed (April 2026 letter) — [Amazon](https://www.aboutamazon.com/news/company-news/amazon-ceo-andy-jassy-2025-letter-to-shareholders)
- Unpowered rather than unsold: AWS racks staged in warehouses for lack of site power (October 2026); critic Ed Zitron estimated $200–300B of AI chips industry-wide sitting unpowered (an outside estimate, not a measured figure) — [Yahoo Finance](https://finance.yahoo.com/technology/ai/articles/amazons-nvidia-chips-sitting-warehouses-180630226.html)
- CoreWeave Q3 2026: backlog $132.5B; capex guidance raised because it is deploying sooner than planned [secondary] — [SEC-API analysis](https://sec-api.io/insights/coreweave-crwv-q3-2026-earnings-132-5bn-backlog-4-6-gw-contracted-power-and-46-9bn-of-debt-sec-filing-analysis)
- Counter-signals: Oracle's backlog fell to $638B despite $42B of new deals [secondary]; OpenAI reportedly missed Q4 targets — [Tekedia](https://www.tekedia.com/oracle-backlog-falls-to-638bn-as-ai-chip-rules-disrupt-contracts-despite-42bn-in-new-deals/); [Yahoo Finance](https://finance.yahoo.com/markets/stocks/articles/bad-news-oracle-openai-must-170602551.html)
- Speculative pipeline: Texas has about 474 GW of requests but only about 8.9 GW approved to energise; PJM is revising forecasts to allow that some proposed data centres never draw power — [LoadAtlas](https://theloadatlas.com/power/ercot-large-load-queue/); [TED Magazine](https://tedmag.com/pjm-warns-of-outages-by-2027-as-data-centers-strain-grid/)

### Inferences
- Present-tense utilisation is full. The overbuild debate is about 2028 and later, and about whether today's contracts (five-year terms with a handful of AI labs) will be honoured.
- The December divergence between traded and list prices for H100s is the first price signal worth tracking in 2027. If spot prices for older chips keep falling as Rubin ramps, it strengthens the short-useful-life argument without implying weak demand for new capacity.
- "Overbuild" in announcements coexists with "underbuild" in energised megawatts. Half or more of announced projects slip, which protects incumbents with live capacity (AWS) from near-term glut.

### Gaps
- No hyperscaler publishes utilisation rates; "monetised as installed" is management's characterisation.
- No measured count of unpowered chips exists; the $200–300B figure is a critic's estimate.
- GPU price indexes are young, vendor-run and disagree with each other.

## 9. Reliability: major AWS outages, 2025–2026

### Takeaway
AWS's reliability record worsened in kind as well as count: after the October 2025 software failure in Northern Virginia, 2026 added a physical cooling failure in the same region and the loss of cloud facilities, and customer data, to military attack. Northern Virginia remains the common point, and it is also where the grid operator now warns of data-centre curtailment in 2027.

### Cited Findings
- [older] October 19–20, 2025, US-EAST-1 (Northern Virginia): a race condition in DynamoDB's automated DNS management left an empty DNS record for the regional endpoint. DynamoDB errors ran from 11:48 PM to 2:40 AM Pacific, and knock-on disruption lasted about 14–15 hours, affecting services in more than 60 countries. AWS disabled the DNS automation worldwide pending fixes — [The Register](https://www.theregister.com/2025/10/23/amazon_outage_postmortem/?td=rt-3a); [InfoQ](https://www.infoq.com/news/2025/11/aws-dynamodb-outage-postmortem)
- [older] December 2025: the Financial Times reported (February 2026) a 13-hour interruption after engineers let the Kiro AI coding tool make changes; AWS said it was limited to Cost Explorer in one region and blamed user error — [Reuters via Investing.com](https://www.investing.com/news/stock-market-news/amazons-cloud-unit-hit-by-at-least-two-outages-involving-ai-tools-ft-says-4515160); [Computerworld](https://www.computerworld.com/article/4136512/what-really-caused-that-aws-outage-in-december.html)
- March 1, 2026: Iranian drone strikes hit two AWS data centres in the UAE directly and damaged a Bahrain facility, causing regional outages in banking, payments and enterprise software — [CNBC](https://www.cnbc.com/2026/03/02/amazon-says-drone-strikes-damaged-3-facilities-in-uae-and-bahrain.html); [Fortune](https://fortune.com/2026/03/09/irans-attacks-on-amazon-data-centers-in-uae-bahrain-signal-a-new-kind-of-war-as-ai-plays-an-increasingly-strategic-role-analysts-say/)
- September 15, 2026: AWS said it cannot recover customer data in the Bahrain region or in one availability zone of the UAE region and will not restore access to the damaged facilities; an update on Bahrain is promised for early 2027 — [CNBC](https://www.cnbc.com/2026/09/15/aws-cant-restore-service-to-bahrain-uae-6-months-after-iran-strikes.html); [Data Center Dynamics](https://www.datacenterdynamics.com/en/news/aws-unable-to-restore-access-to-data-centers-hit-by-iran-strikes/)
- May 7–8, 2026, US-EAST-1: a cooling failure ("thermal event") in one availability zone caused a power loss lasting 20–28 hours by different accounts; Coinbase was down for hours; AWS had published no full post-event summary by December 25, 2026 [secondary blogs] — [The Tech Marketer](https://thetechmarketer.com/aws-outage-north-virginia-2026/); [Tech Insider](https://tech-insider.org/aws-outage-us-east-1-2026/)
- November 15, 2026, US-EAST-1: IAM Identity Center sign-in failures and load-balancer problems in one zone; no root cause published as of December 14 [secondary] — [Control Plane](https://controlplane.com/blog/post/aws-us-east-1-outage-november-15-2026)
- Forward risk: PJM's proposed data-centre-first curtailment and Dominion's remote load-shedding capability apply to the Northern Virginia zone in summer 2027 — [T&D World](https://www.tdworld.com/policy/news/55426460/reliability-crossroads-pjm-warns-load-shedding-risks-from-data-centers-could-emerge-in-2027-13-state-ferc-complaint-seeks-grid-control)

### Inferences
- Three distinct failure classes in 14 months (control-plane software, physical cooling, kinetic attack) weaken the argument that a hyperscale cloud is more reliable than any alternative, and strengthen customer demand for multi-region, multi-cloud and sovereign designs. The European Sovereign Cloud independence test in October 2026 reads as a response.
- Cooling failures become more likely as rack densities rise and liquid cooling spreads; the May 2026 event may be an early instance rather than a one-off.
- Permanent data loss in Bahrain is the more damaging precedent commercially, because it breaks the durability promise rather than the availability promise.
- If PJM curtails data centres in 2027, AWS's largest region would run on backup generation during grid emergencies, adding an operational risk AWS does not control.

### Gaps
- No AWS post-event summaries were available for the May or November 2026 incidents; causes come from third-party write-ups.
- No figures on customer credits, churn or contract effects from any 2026 incident.
- A StatusGator "warning" for December 12, 2026 could not be tied to a described event.
- AWS's rebuild plan for Bahrain and the UAE is undisclosed.
