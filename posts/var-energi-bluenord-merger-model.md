When one company buys another and pays with its own shares, its existing shareholders end up owning a smaller slice of a bigger company. The question every investment bank asks before such a deal is simple: **is each share worth more or less afterwards?** Bankers call this an *accretion/dilution* analysis, and it is one of the most common models junior bankers build.

To learn how it works, I built one for a real Norwegian deal: Vår Energi's purchase of BlueNord, announced in July 2026.

## The deal

Vår Energi is one of the largest oil and gas producers in Norway. BlueNord owns a share of oil and gas fields in the Danish North Sea, including the large Tyra gas field. In July 2026, the two agreed to combine, creating what they describe as Europe's largest independent oil and gas producer.<sup class="fn" id="cite-1"><a href="#ref-1">1</a></sup>

For each BlueNord share, owners receive **9.7153 new Vår Energi shares plus NOK 76.83 in cash**.<sup class="fn" id="cite-1-2"><a href="#ref-1">1</a></sup> In total, that is about 248 million new Vår Energi shares and NOK 1.96 billion in cash, a deal worth about NOK 12.8 billion (USD 1.3 billion).<sup class="fn" id="cite-2"><a href="#ref-2">2</a></sup> BlueNord's shareholders end up owning about 9% of the combined company.

The deal still needs final approvals and is expected to complete around the end of 2026. BlueNord's shareholders approved it in August.<sup class="fn" id="cite-1-3"><a href="#ref-1">1</a></sup><sup class="fn" id="cite-6"><a href="#ref-6">6</a></sup>

## How the model works

The idea is to pretend the two companies had already been combined for a full year, and compare that with Vår Energi on its own. I use 2025, the latest full year:<sup class="fn" id="cite-3"><a href="#ref-3">3</a></sup><sup class="fn" id="cite-4"><a href="#ref-4">4</a></sup>

1. **Add up the two companies' results:** profit, cash flow and free cash flow (the cash left after investments).
2. **Adjust for the deal:** add the cost savings the companies expect, and subtract the interest on the cash Vår Energi pays out.
3. **Divide by the new number of shares,** including the new shares given to BlueNord's owners.
4. **Compare with Vår Energi alone.** If the number per share goes up, the deal is *accretive*. If it goes down, it is *dilutive*.

The companies expect USD 250–300 million of savings after tax in total over 2027–2032, mainly from cheaper financing and lower overhead costs.<sup class="fn" id="cite-1-4"><a href="#ref-1">1</a></sup> I spread the midpoint evenly, which gives about USD 46 million a year.

## The result

<figure class="post-chart chart-plain">
<p class="chart-title">Change per share for Vår Energi's shareholders</p>
<p class="chart-sub">Pro forma 2025, compared with Vår Energi on its own</p>
<svg viewBox="0 0 560 280" role="img" aria-label="Change per share for Vår Energi shareholders after the BlueNord deal" style="font-variant-numeric:tabular-nums"><line x1="48" x2="550" y1="222.0" y2="222.0" stroke="var(--line)"/><text x="42" y="226.0" text-anchor="end" font-size="11.5" fill="var(--ink-soft)">-4%</text><line x1="48" x2="550" y1="182.4" y2="182.4" stroke="var(--ink)"/><text x="42" y="186.4" text-anchor="end" font-size="11.5" fill="var(--ink-soft)">0%</text><line x1="48" x2="550" y1="142.8" y2="142.8" stroke="var(--line)"/><text x="42" y="146.8" text-anchor="end" font-size="11.5" fill="var(--ink-soft)">4%</text><line x1="48" x2="550" y1="103.2" y2="103.2" stroke="var(--line)"/><text x="42" y="107.2" text-anchor="end" font-size="11.5" fill="var(--ink-soft)">8%</text><line x1="48" x2="550" y1="63.6" y2="63.6" stroke="var(--line)"/><text x="42" y="67.6" text-anchor="end" font-size="11.5" fill="var(--ink-soft)">12%</text><line x1="48" x2="550" y1="24.0" y2="24.0" stroke="var(--line)"/><text x="42" y="28.0" text-anchor="end" font-size="11.5" fill="var(--ink-soft)">16%</text><rect x="82.8" y="128.0" width="46.9" height="54.5" fill="#6b2fa0"/><text x="106.2" y="123.0" text-anchor="middle" font-size="12" font-weight="600" fill="var(--ink)">+5.5%</text><rect x="133.7" y="177.4" width="46.9" height="5.0" fill="#9fb0cc"/><text x="157.1" y="172.4" text-anchor="middle" font-size="12" font-weight="600" fill="var(--ink)">+0.5%</text><text x="131.7" y="240.0" text-anchor="middle" font-size="12" fill="var(--ink)">Earnings</text><rect x="250.1" y="182.4" width="46.9" height="1.0" fill="#6b2fa0"/><text x="273.6" y="177.4" text-anchor="middle" font-size="12" font-weight="600" fill="var(--ink)">0.0%</text><rect x="301.0" y="182.4" width="46.9" height="9.9" fill="#9fb0cc"/><text x="324.4" y="206.3" text-anchor="middle" font-size="12" font-weight="600" fill="var(--ink)">-1.0%</text><text x="299.0" y="240.0" text-anchor="middle" font-size="12" fill="var(--ink)">Cash flow</text><text x="299.0" y="254.0" text-anchor="middle" font-size="12" fill="var(--ink)">from operations</text><rect x="417.5" y="49.7" width="46.9" height="132.7" fill="#6b2fa0"/><text x="440.9" y="44.7" text-anchor="middle" font-size="12" font-weight="600" fill="var(--ink)">+13.4%</text><rect x="468.3" y="74.5" width="46.9" height="107.9" fill="#9fb0cc"/><text x="491.8" y="69.5" text-anchor="middle" font-size="12" font-weight="600" fill="var(--ink)">+10.9%</text><text x="466.3" y="240.0" text-anchor="middle" font-size="12" fill="var(--ink)">Free cash</text><text x="466.3" y="254.0" text-anchor="middle" font-size="12" fill="var(--ink)">flow</text><rect x="48" y="268" width="11" height="11" fill="#6b2fa0"/><text x="64" y="278" font-size="11.5" fill="var(--ink-soft)">With expected synergies</text><rect x="238" y="268" width="11" height="11" fill="#9fb0cc"/><text x="254" y="278" font-size="11.5" fill="var(--ink-soft)">Without synergies</text></svg>
<figcaption>Source: Vår Energi and BlueNord 2025 reports, deal announcement, own calculations.</figcaption>
</figure>

- **Earnings per share rise about 5.5%** with the expected savings, but only about 0.5% without them.
- **Cash flow from operations per share is roughly unchanged.** The deal needs about USD 50 million a year in savings just to break even on this measure, which is close to what the companies expect.
- **Free cash flow per share rises about 13%,** even without any savings.

## Why free cash flow rises so much

This was the most interesting part for me. It comes down to the price each side is paid in.

Vår Energi pays with its own shares. At the price implied by the deal, the market valued Vår Energi at about **6.8 times its free cash flow**. In return, it got BlueNord for about **3.6 times BlueNord's free cash flow**. When you pay with something the market values highly to buy something valued lower, the result per share goes up. Measured on profit instead, the two companies were valued almost the same (about 13–14 times), which is why earnings per share barely change without savings.

There is a good reason BlueNord's free cash flow is so high. Its big investment in the Tyra field was finished, so in 2025 it spent only about USD 43 million on new investments, against more than USD 400 million of operating cash flow. Vår Energi, by contrast, is still investing heavily in new fields.

## Who gets the better deal?

A common way to check fairness is a *contribution analysis*: compare what each side brings to the combined company with the ownership it receives.

<figure class="post-chart chart-plain">
<p class="chart-title">What BlueNord brings, compared with what its owners receive</p>
<p class="chart-sub">BlueNord's share of the combined company, 2025 figures (production: 2026 guidance)</p>
<svg viewBox="0 -16 560 266" role="img" aria-label="BlueNord share of the combined company compared with the ownership its shareholders receive" style="font-variant-numeric:tabular-nums"><line x1="170.0" x2="170.0" y1="16" y2="220" stroke="var(--line)"/><text x="170.0" y="236" text-anchor="middle" font-size="11.5" fill="var(--ink-soft)">0%</text><line x1="257.5" x2="257.5" y1="16" y2="220" stroke="var(--line)"/><text x="257.5" y="236" text-anchor="middle" font-size="11.5" fill="var(--ink-soft)">5%</text><line x1="345.0" x2="345.0" y1="16" y2="220" stroke="var(--line)"/><text x="345.0" y="236" text-anchor="middle" font-size="11.5" fill="var(--ink-soft)">10%</text><line x1="432.5" x2="432.5" y1="16" y2="220" stroke="var(--line)"/><text x="432.5" y="236" text-anchor="middle" font-size="11.5" fill="var(--ink-soft)">15%</text><line x1="520.0" x2="520.0" y1="16" y2="220" stroke="var(--line)"/><text x="520.0" y="236" text-anchor="middle" font-size="11.5" fill="var(--ink-soft)">20%</text><text x="162" y="39.0" text-anchor="end" font-size="12.5" fill="var(--ink)">Free cash flow</text><rect x="170" y="22" width="320.2" height="26" fill="#1b2a4a"/><text x="495.2" y="39.0" font-size="12" font-weight="600" fill="var(--ink)">18.3%</text><text x="162" y="79.0" text-anchor="end" font-size="12.5" fill="var(--ink)">Net debt</text><rect x="170" y="62" width="269.5" height="26" fill="#1b2a4a"/><text x="444.5" y="79.0" font-size="12" font-weight="600" fill="var(--ink)">15.4%</text><text x="162" y="119.0" text-anchor="end" font-size="12.5" fill="var(--ink)">Net profit</text><rect x="170" y="102" width="180.2" height="26" fill="#1b2a4a"/><text x="355.2" y="119.0" font-size="12" font-weight="600" fill="var(--ink)">10.3%</text><text x="162" y="159.0" text-anchor="end" font-size="12.5" fill="var(--ink)">Production</text><rect x="170" y="142" width="176.8" height="26" fill="#1b2a4a"/><text x="351.8" y="159.0" font-size="12" font-weight="600" fill="var(--ink)">10.1%</text><text x="162" y="199.0" text-anchor="end" font-size="12.5" fill="var(--ink)">Operating cash flow</text><rect x="170" y="182" width="145.2" height="26" fill="#1b2a4a"/><text x="335" y="199.0" font-size="12" font-weight="600" fill="var(--ink)">8.3%</text><line x1="328.4" x2="328.4" y1="12" y2="220" stroke="#e04f12" stroke-width="2" stroke-dasharray="5 3"/><text x="332.4" y="20" font-size="11.5" font-weight="600" fill="#e04f12">Ownership received: 9.05%</text></svg>
<figcaption>Source: company reports, own calculations.</figcaption>
</figure>

BlueNord's owners receive about 9% of the combined company. They bring 10% of the profit and production, and 18% of the free cash flow, but also 15% of the debt, and only 8% of the operating cash flow. On these numbers, the split looks roughly balanced, perhaps slightly in Vår Energi's favour on cash flow, and slightly in BlueNord's favour on debt.

## My reflections

Building the model taught me that "accretive" depends a lot on *which* number you look at. The same deal looks neutral on operating cash flow, slightly positive on earnings and clearly positive on free cash flow. A banker presenting the deal may naturally highlight the most favourable measure. Vår Energi itself says the deal adds value per share on production, reserves, cash flow and free cash flow.<sup class="fn" id="cite-1-5"><a href="#ref-1">1</a></sup>

It also showed me how much depends on the savings. Without them, earnings per share are almost unchanged. With them, the deal looks clearly positive. Savings that come mainly from cheaper financing seem more realistic than savings that depend on cutting costs, which may make these fairly believable.

Finally, a simple model like this leaves a lot out. Oil and gas prices, production in later years, accounting for the purchase price, and Norwegian and Danish petroleum taxes could all change the picture. But as a first check of whether a deal makes sense per share, it is exactly the kind of analysis banks start with.

<details class="post-details">
<summary>The numbers, for finance readers</summary>

**Inputs (USD m, FY2025).** Vår Energi: net profit 846, CFFO after tax 4,607, FCF 1,671, NIBD 5,258, 2,496.4m shares.<sup class="fn" id="cite-4-2"><a href="#ref-4">4</a></sup><sup class="fn" id="cite-5"><a href="#ref-5">5</a></sup> BlueNord: net result 97.5, operating cash flow 416.5, capex 42.5 (FCF 374.0), NIBD 957.3, 25.57m shares.<sup class="fn" id="cite-3-2"><a href="#ref-3">3</a></sup>

**Deal.** 248.4m new shares and NOK 1,964m (USD 204m) cash. The total value of NOK 12.84bn implies a Vår Energi share price of about NOK 43.8 and an equity value for BlueNord of about USD 1.33bn (EV about USD 2.29bn including BlueNord's net debt).<sup class="fn" id="cite-1-6"><a href="#ref-1">1</a></sup><sup class="fn" id="cite-2-2"><a href="#ref-2">2</a></sup>

**Adjustments.** After-tax synergies of USD 45.8m a year (USD 275m over six years). Cash consideration financed with debt at an assumed 4% after tax (USD 8.2m a year). No purchase price allocation, transaction costs or differences in accounting policies.

| USD per share | Alone | Pro forma | Change | No syn. |
|---|---|---|---|---|
| Earnings | 0.339 | 0.357 | +5.5% | +0.5% |
| Operating cash flow | 1.846 | 1.844 | −0.1% | −1.0% |
| Free cash flow | 0.669 | 0.759 | +13.4% | +10.9% |

**Sensitivity (EPS change).** With synergies of 0 to USD 100m a year and an after-tax cost of debt of 3–6%, EPS changes by between about +0.1% and +11.5%.

**Caveats.** Earnings per share are calculated as net profit divided by shares outstanding (USD 0.339), which differs slightly from the EPS Vår Energi reports. 2025 is a single year: BlueNord's production was still rising after Tyra's restart, so a full year at 2026 production levels would likely look more favourable for the deal.

**Model.** The workbook has every input with its source, the pro forma calculation, break-even synergies, contribution analysis, valuation comparison and sensitivity table: <a href="assets/files/var_bluenord_merger_model.xlsx" download>Download the merger model (.xlsx)</a>

</details>

---

## Sources

1. <span id="ref-1"></span>Vår Energi (21 July 2026). [*Vår Energi to combine with BlueNord, building the largest independent producer of oil and gas in Europe*](https://news.cision.com/var-energi-asa/r/var-energi-to-combine-with-bluenord--building-the-largest-independent-producer-of-oil-and-gas-in-eur,c4376331). Stock exchange release. <a class="fn-back" href="#cite-1" aria-label="Back to text">↩</a>
2. <span id="ref-2"></span>Offshore Technology (22 July 2026). [*Vår Energi to acquire BlueNord in $1.3bn deal*](https://www.offshore-technology.com/news/var-energi-to-acquire-bluenord-1-3bn-deal/). <a class="fn-back" href="#cite-2" aria-label="Back to text">↩</a>
3. <span id="ref-3"></span>BlueNord (24 February 2026). [*Fourth quarter report 2025*](https://live.euronext.com/sites/default/files/company_press_releases/attachments_oslo/2026/02/24/666524_BlueNord_Q4_2025_Report.pdf?VersionId=dAujqz8jg5ltyJTdb9MO6OYAopbYcZVk). <a class="fn-back" href="#cite-3" aria-label="Back to text">↩</a>
4. <span id="ref-4"></span>Vår Energi (2026). [*Fourth quarter 2025 report*](https://www.marketscreener.com/news/var-energi-q4-2025-report-fourth-quarter-2025--ce7e5adfdd8df125), via MarketScreener. <a class="fn-back" href="#cite-4" aria-label="Back to text">↩</a>
5. <span id="ref-5"></span>Vår Energi (2026). [*Interim report, first quarter 2026*](https://mb.cision.com/Main/21086/4338257/4051031.pdf) (shares outstanding, production guidance). <a class="fn-back" href="#cite-5" aria-label="Back to text">↩</a>
6. <span id="ref-6"></span>BlueNord (24 August 2026). [*Minutes from extraordinary general meeting: merger plan with Vår Energi approved*](https://www.inderes.dk/en/releases/bluenord-minutes-from-extraordinary-general-meeting-merger-plan-with-var-energi-approved). <a class="fn-back" href="#cite-6" aria-label="Back to text">↩</a>

*Based on public information and my own simplified model. Student analysis, not investment advice.*
