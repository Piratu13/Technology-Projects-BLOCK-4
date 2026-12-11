
# REPORT — Environmental Impacts of Data Centres & Digital Platforms

> **Instructions**: Work in **pairs**. Use this template to write your 2–3 page Markdown report. Replace all prompts with your content and delete helper text.

First, choose:
- **One data‑centre operator** (e.g., AWS, Azure/Microsoft, Google, Equinix, Digital Realty, OVH) and
- **One digital platform** (e.g., YouTube, Instagram, Netflix, TikTok, X, or a generative‑AI service).

> Keep claims grounded in the companies’ published reports or reputable analyses. **Link and cite every number.**

---

## 1) Executive summary (≈150 words)
This report examines Google as a data-centre operator and X as a
digital platform, focusing on electricity, carbon emissions and
water. Google's reporting shows growing electricity demand and
location-based emissions alongside progress in market-based
operational emissions. [1][3] Its water disclosures demonstrate
substantial consumption, making local water availability and
cooling choices important considerations. [4]

For X, historical Twitter commitments were identified, but current,
comprehensive platform-specific environmental figures were not
found in the sources reviewed. [10][11] This prevents a reliable
comparison of the two companies' environmental performance.

Google should expand integrated site-level reporting of electricity
emissions, water efficiency and peak-day demand to support decisions
that account for local conditions. X should establish a transparent
environmental inventory and use it to evaluate carbon-aware scheduling
for non-urgent workloads. Both recommendations prioritise measurable
improvements while recognising that lower carbon emissions, lower
water consumption and responsive services require careful trade-offs.

---

## 2) Case A — Data‑centre operator: Google 

### 2.1 What they report (energy, carbon by scope, water)

- **Electricity demand:** Google reports that its electricity demand
  increased by 37% in 2025 compared with the previous year. [1]

- **Renewable electricity:** Google matched 100% of its annual
  electricity consumption with renewable energy purchases.
  Annual matching does not establish that every facility runs
  on carbon-free electricity every hour. [1]

- **Operational emissions:** Scope 1 and Scope 2 market-based
  emissions together fell by 2% year-on-year. This measure does
  not represent Google's complete value-chain footprint. [1]

- **Supply-chain emissions:** Google reports a 25% year-on-year
  increase in supply-chain emissions, highlighting the impact
  of expanding AI infrastructure. [1]

- **Water:** Google's water stewardship projects replenished
  approximately 7.7 billion gallons in 2025, equivalent to about
  78% of its freshwater consumption. This is a replenishment
  measure, rather than a reduction in water consumption. [2]

- **Scope 2 location-based emissions:** Alphabet's global emissions
  increased from 11,067,100 tCO₂e in 2024 to 15,148,700 tCO₂e
  in 2025. These are company-wide figures, rather than a single
  region or data-centre-only total. [3]

- **Electricity consumption:** Data centres consumed
  42,415,800 MWh in 2025, compared with Alphabet's total
  electricity consumption of 43,586,600 MWh. [4]

- **Water consumption:** Data centres consumed 10,523 million
  gallons in 2025. Including offices and other facilities,
  Alphabet's total was 10,869 million gallons. Consumption
  includes water evaporated rather than returned after use. [4]

- **WUE reporting:** A directly reported fleet-wide WUE figure
  was not identified in the sources reviewed. Water consumption
  is therefore reported here without presenting an estimated
  WUE as an official company metric.

### 2.2 LB vs MB in practice

Location-based (LB) emissions reflect the average emissions
intensity of the electricity grids where consumption occurs.

Market-based (MB) emissions account for qualifying electricity
contracts and energy certificates, so they can differ substantially
from LB figures. [5]

For engineering decisions about workload location and timing,
regional and hourly grid-emissions data provide a more relevant
signal than annual renewable-energy matching alone.
Google Cloud's Carbon Footprint tool reports estimated LB and MB
emissions for covered services, with breakdowns by project,
product and region, helping customers identify improvements. [6]

### 2.3 Risks & trade‑offs (grid & water) 

Google's data-centre locations must balance electricity emissions,
grid capacity, water availability and latency—the delay users
experience. Choosing a lower-carbon region may reduce emissions,
but greater distance from users can increase latency. Large,
concentrated data-centre loads can also strain local grids. [7]
Cooling creates another trade-off: evaporative systems consume
water but can require less electricity than refrigeration-based
alternatives, while dry cooling reduces direct water consumption
but may increase electricity demand. Google states that it
considers local energy and water conditions, including recycled
water or air cooling where water risk is high. [8] Hot weather can
cause peaks in cooling-water demand, so annual consumption alone
does not reveal the pressure placed on local water infrastructure.
Site-level assessments should therefore consider peak-day demand
and local water stress alongside carbon emissions. [9]

---

## 3) Case B — Digital platform: X

### 3.1 What’s public (policies, metrics)

Twitter, now X, published its first Global Impact Report in 2021,
covering environmental and other corporate-responsibility
activities. Its environmental strategy included renewable energy,
data-centre efficiency and carbon-offset projects. [10]

In 2019, Twitter announced a target to achieve 100% carbon-neutral
power sourcing in its existing data centres by the end of 2022.
This was a historical target; the sources reviewed do not establish
whether it was achieved or remains part of X's current strategy. [11]

No current, comprehensive X-specific figures for electricity use,
Scope 1–3 emissions, water consumption or renewable-electricity
coverage were identified in this review. This limits assessment
of its present environmental performance. Missing disclosure
should not be interpreted as evidence of low environmental impact.

10. Twitter (2021). Introducing Twitter’s Global Impact Report.
    https://blog.x.com/en/company/introducing-twitters-global-impact-report

11. Twitter (2019). Taking steps toward sustainability this Earth Day.
    https://blog.x.com/en_us/topics/company/2019/taking-steps-toward-sustainability-this-earth-day

### 3.2 Operational realities & carbon‑aware opportunities 

X supports workloads including personalised feed recommendations,
content storage and media delivery. Its published recommendation
code describes services for selecting, ranking and serving posts,
although it does not establish which workloads consume the most
energy. [12] A realistic opportunity would be to schedule non-urgent
batch analytics during hours when the local electricity grid has
lower carbon intensity. Google documents this approach for flexible
computing workloads. [13] For X, this is a proposed improvement,
rather than a verified existing practice. Tasks should retain
completion deadlines, while live feeds, messaging and safety-critical
processing remain responsive. This could reduce location-based
electricity emissions without delaying normal user interactions;
actual savings would require measurement.

12. X (n.d.). X's Recommendation Algorithm.
    https://github.com/twitter/the-algorithm

13. Google Cloud (n.d.). Optimize resource usage for sustainability.
    https://docs.cloud.google.com/architecture/framework/sustainability/optimize-resource-usage

### 3.3 Water awareness 

X relies on computing infrastructure whose cooling and electricity
supply can consume water, but the sources reviewed did not provide
current X-specific water consumption, facility locations or WUE.
Its exposure to water-stressed regions therefore cannot be reliably
assessed. Where supporting facilities use evaporative cooling,
hot weather could increase water demand and pressure on local
supplies. [9] X should publish annual water withdrawal and consumption,
identify facilities or suppliers in water-stressed areas, and report
WUE and peak-day demand with clear measurement boundaries.

---

## 4) Two concrete recommendations

- **For Google:** Over the next year, expand site-level reporting
  to show location-based electricity emissions, water consumption,
  consistently defined WUE and peak-day water demand together.
  Google's existing disclosures provide substantial information,
  but annual totals alone cannot show whether cooling demand
  coincides with local water shortages. [3][4][9] Use these indicators
  to guide cooling choices and flexible-workload scheduling,
  considering grid capacity, water stress and service requirements.
  This would help engineers assess carbon and water trade-offs
  together and allow communities to understand local impacts.

- **For X:** Over the next year, publish an environmental inventory
  covering electricity, Scope 1–3 emissions and water, with clear
  reporting boundaries and explanations of how supplier impacts
  are allocated. The historical commitments identified in this
  review do not establish current performance. [10][11] Use the
  resulting measurements to pilot carbon-aware scheduling for
  non-urgent batch analytics, maintaining completion deadlines
  and protecting live services. [13] Publish measured emissions
  changes, task completion times and any water implications,
  so that benefits can be evaluated without assuming that
  shifting workloads automatically reduces every environmental impact.
---

## References

1. Google (2026). Read our 11th annual Environmental Report.
   https://blog.google/company-news/outreach-and-initiatives/sustainability/2026-environmental-report/

2. Google (2026). 2026 Environmental Report.
   https://sustainability.google/google-2026-environmental-report/

3. Google (2026). Environmental Report — environmental metrics data tables, Scope 2 location-based emissions.
   https://sustainability.google/files/google-2026-environmental-report.pdf#page=90

4. Alphabet (2026). Independent Accountants' Review Report:
   Schedules of Select Environmental Metrics for 2025.
   https://storage.googleapis.com/gweb-mobius-cdn/sustainability/uploads/6b09a7cbecbf228f4d30ad089301578eb599425e.pdf

5. GHG Protocol (2015). Scope 2 Guidance.
   https://ghgprotocol.org/scope-2-guidance

6. Google Cloud (n.d.). Carbon Footprint reporting methodology.
   https://docs.cloud.google.com/carbon-footprint/docs/methodology

7. International Energy Agency (2025). Energy and AI:
   Energy demand from AI.
   https://www.iea.org/reports/energy-and-ai/energy-demand-from-ai

8. Google (n.d.). Advancing responsible water use at our data centres.
   https://datacenters.google/water/

9. California State Assembly (2026). Commercial, Industrial and Institutional Water Use background paper.
   https://awpw.assembly.ca.gov/system/files/2026-03/cii-water-use-background.pdf

10. Twitter (2021). Introducing Twitter’s Global Impact Report.
    https://blog.x.com/en/company/introducing-twitters-global-impact-report

11. Twitter (2019). Taking steps toward sustainability this Earth Day.
    https://blog.x.com/en_us/topics/company/2019/taking-steps-toward-sustainability-this-earth-day

12. X (n.d.). X's Recommendation Algorithm.
    https://github.com/twitter/the-algorithm

13. Google Cloud (n.d.). Optimize resource usage for sustainability.
    https://docs.cloud.google.com/architecture/framework/sustainability/optimize-resource-usage
