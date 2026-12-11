
# REPORT — Environmental Impacts of Data Centres & Digital Platforms

> **Instructions**: Work in **pairs**. Use this template to write your 2–3 page Markdown report. Replace all prompts with your content and delete helper text.

First, choose:
- **One data‑centre operator** (e.g., AWS, Azure/Microsoft, Google, Equinix, Digital Realty, OVH) and
- **One digital platform** (e.g., YouTube, Instagram, Netflix, TikTok, X, or a generative‑AI service).

> Keep claims grounded in the companies’ published reports or reputable analyses. **Link and cite every number.**

---

## 1) Executive summary (≈150 words)
*Give one‑sentence findings for (a) the data‑centre operator or (b) the digital platform. State the single most impactful improvement you recommend to each, with one reason why it would help.*

              Environmental impact of Microsoft data centre
              
      To mitigate the environmental impact of Microsoft data centers, the strongest solution is transitioning to closed-loop liquid cooling systems. Traditional data centers consume massive amounts of electricity and millions of liters of freshwater for evaporative air cooling, which strains local ecosystems. By deploying direct-to-chip cold plates and zero-water evaporation designs, Microsoft circulates liquid coolant directly onto hot processors in a sealed loop.
This approach eliminates ongoing water waste after initial filling, saving up to 125 million liters of freshwater per facility annually. Furthermore, liquid transfers heat far more efficiently than air, cutting total facility energy demand by 15–20% and reducing greenhouse gas emissions by up to 21%. Combined with 100% renewable energy procurement, closed-loop cooling directly solves both the water scarcity and carbon footprint challenges of modern AI infrastructure.

                 Environmental impact of Digital platform youtue

      To mitigate YouTube's environmental impact, the most effective solution is implementing an audio-only default mode for music and podcasts.
This approach is superior because it targets user behavior without requiring expensive hardware upgrades or complex infrastructure changes. Video streaming demands massive energy to transmit high-resolution visual data through servers and networks, yet millions of users play YouTube solely for background audio. By making audio-only the standard setting for non-visual content, the platform drastically reduces bandwidth usage and data center workloads.
Unlike relying on users to manually lower their video resolution or waiting for entire power grids to transition to green energy, an audio-first feature delivers immediate energy savings at scale. It seamlessly preserves the user experience while effortlessly cutting the platform's overall carbon footprint

---

## 2) Case A — Data‑centre operator: <Noelle Walsh>

### 2.1 What they report (energy, carbon by scope, water)
*Bullet the most recent **quantitative** facts the operator discloses. Include any notes on Scope 1/2/3, renewable/clean‑power strategy, and **water** (e.g., WUE or water‑reduction initiatives). Each item should end with an inline citation link.*

Headline emissions
•	Microsoft's total emissions went up because of the AI boom. The company says the rise came mainly from expanding its datacenter infrastructure and from no longer using non-additional unbundled renewable energy certificates. 

Scope

•	Scope 1 rose mostly because of an accounting choice, not because Microsoft started using dirtier power. Microsoft says it is prioritizing investments that bring net new power to grids. That raises reported emissions in the near term, but it lets the company build new carbon-free energy instead of relying on certificates alone. Microsoft blog blogs.microsoft.com
•	Scope 2 is still the largest part of the footprint, because building datacenters requires servers, steel, and concrete. The construction spike keeps Scope 3 as the biggest share of Microsoft's carbon footprint. The Register theregister

Renewable / clean-power strategy

•	The strategy is shifting from buying certificates to building new capacity. Microsoft says it is putting its money into long-term, higher-impact investments in carbon reduction, carbon removal, and carbon-free energy, and its renewable program now centers on long-term PPAs. Data Fact Sheet cdn-dynmedia-1.microsoft.com

Water

•	The main approach is to design water out of cooling. Microsoft introduced an AI-optimized datacenter design that uses no water for cooling during operations, by recirculating water through a closed-loop, direct-to-chip system. Microsoft blog blogs.microsoft.com
•	Replenishment balances out the water it still uses, but Microsoft admits global totals aren't the whole story. The company says it is proud of the milestone but that replenishing global volumes is not enough, because water stress is local to each watershed. Microsoft blog blogs.microsoft.com




### 2.2 LB vs MB in practice (2–4 sentences)
*Explain the difference between **location‑based (LB)** and **market‑based (MB)** emissions for electricity, and why LB is the right view for **engineering choices** (region/time). If available, add one sentence referencing your operator’s cloud carbon tooling (e.g., AWS CCFT, Google Carbon Footprint, Azure Carbon Optimisation) and what it shows.*

Location-based (LB)

- What it measures: It uses the average emissions of the energy grid where consumption takes place, so it reflects the physical electricity a datacenter actually draws. 
- When to use it: For engineering choices. Its value changes with region and time of day, so moving or rescheduling a workload changes the result.

*Market-based (MB)

- What it measures: It takes the location-based number and subtracts any renewable energy purchases for the workload, so it reflects contracts such as PPAs and certificates. 
- When to use it: For corporate reporting and tracking procurement strategy. It is the method behind Microsoft's targets and its Emissions Impact Dashboard, whose Scope 2 calculation accounts for Microsoft's renewable energy power purchases. 


### 2.3 Risks & trade‑offs (grid & water) (≈1 paragraph)
*Discuss siting/latency vs. carbon trade‑offs and **water** considerations (evaporative vs air/refrigerant cooling; potential **peak‑day water spikes**). Cite at least **two** sources here.*

Choosing a datacenter site means balancing latency, carbon, and water. Sites close to users give low latency but may sit on carbon-heavy grids, so the best workloads to move to cleaner regions are delay-tolerant ones like batch jobs and AI training, which can be scheduled to cut their footprint by using differences in carbon intensity across time and location . For cooling, evaporative systems use the most water, while air-cooled chillers and liquid-cooled AI datacenters use zero water for cooling. Air and refrigerant cooling use more electricity, though, so saving water can add carbon on a dirty grid. Water demand also spikes on hot days, because direct air cooling uses water only when outside air is above 85°F growth. As a result, annual averages can hide peaks that land just when local water supplies are under the most strain.

---

## 3) Case B — Digital platform: <Youtube>

### 3.1 What’s public (policies, metrics)
*Summarise what the platform or its parent company reports about energy/carbon (by scope where applicable) and any relevant targets or initiatives. Use concrete numbers where possible and cite.*

YouTube doesn't publish its own environmental figures. They are reported by its parent company, Google, mainly in the 2026 Environmental Report, which covers 2025.

- Targets: Google aims  to run all operations and data centers on 24/7 carbon-free energy. 
- Emissions by scope (2025): Scope 1 was 86,100 tCO2e, Scope 2 was 2,815,000 market-based and 15,148,700 location-based, and Scope 3 was 15,946,000.
- Trend: Scope 1 and 2 emissions fell 2% even though electricity use rose 37%, but Scope 3 grew 25% and makes up about 80% of the total. 
- Clean energy and efficiency: Google matched 100% of its electricity with renewables for the ninth year in a row and signed deals for more than 12 GW of new clean energy. Its data centers use 83% less overhead energy than the industry average.
- Water: 165 water projects across 97 watersheds replenished about 7.7 billion gallons in 2025, roughly 78% of freshwater consumption. The goal is to replenish more than it consumes by 2030. 

### 3.2 Operational realities & carbon‑aware opportunities (≈1 paragraph)
*Identify the dominant workloads (e.g., video streaming vs. AI inference) and describe **one** realistic way to reduce LB emissions **without harming user experience** (e.g., time‑shifting non‑urgent batch work, region choice for background analytics, demand‑shaping during dirty hours). Cite at least one supporting source.*

YouTube's workloads fall into two groups: always-on, user-facing ones such as video streaming, recommendations and AI inference, which must respond instantly, and flexible background ones such as video processing and transcoding, ML training and analytics. Google's research makes the same split, describing video processing pipelines as flexible workloads that only need to finish within 24 hours, while user-facing services like YouTube run around the clock and are not shifted . The most realistic way to cut location-based emissions without hurting viewers is therefore to time-shift the flexible work, such as re-encoding older videos into more efficient formats, to hours when the local grid is cleanest, while leaving playback untouched. Google already does this: its carbon-intelligent platform shifts non-urgent tasks such as YouTube video processing to cleaner times without affecting the performance of services like YouTube that people rely on around the clock . Because viewers never wait for this background work, the carbon savings come at no cost to user experience.

### 3.3 Water awareness (3–5 sentences)
*If the platform operates first‑party data centres (or relies heavily on hyperscalers in water‑stressed regions), note potential WUE/peak‑day implications. If no data is available, state that and explain what should be reported.*

---  

1. Water Consumption: YouTube uses large data centres to store and stream videos, which require water for cooling and daily operations.

2. Water Efficiency: Google should improve data centre cooling systems and use water-efficient technologies to reduce unnecessary water consumption.

3. Water Scarcity: Data centres located in areas with limited water supplies may put additional pressure on local communities, especially during hot and dry periods.

4. Monitoring and Reporting: YouTube does not publicly provide detailed water consumption figures specifically for its platform. Google should report water usage, recycling efforts and Water Usage Effectiveness (WUE) to show how it reduces its environmental impact.

## 4) Two concrete recommendations (≈150–200 words total)
- **For the operator**: *Write 2–4 sentences. Make it specific, feasible this year (e.g., expand region‑level LB transparency; heat‑reuse; publish WUE and peak‑day capacity; carbon‑aware job slots).*  
- **For the platform**: *Write 2–4 sentences. Example themes: default carbon‑aware scheduling for non‑urgent tasks; nudge background jobs to low‑carbon regions; lightweight formats/bitrates at no QoE loss; publish more granular impact data.*


1. For the Operator – Microsoft Data Centres

Microsoft should improve the environmental efficiency of its data centres by publishing region-level water and energy consumption data, including Water Usage Effectiveness (WUE) and peak-day water demand. This year, it should expand the use of recycled water, efficient cooling systems and heat-reuse technologies to reduce freshwater consumption and energy waste. It should also prioritise operating data centres in regions with lower water stress and greater renewable energy availability.

2. For the Platform – YouTube

YouTube should reduce the environmental impact of video streaming by encouraging efficient video formats and adaptive streaming that maintain video quality while reducing unnecessary data transfer. It should also use carbon-aware scheduling for non-urgent background activities, such as video processing and content optimisation, to run them when renewable electricity is more available. Additionally, YouTube should publish more detailed information about its energy use, carbon emissions and indirect data-centre water consumption to improve environmental transparency.

---

## References (numbered list with links)
*List every source you cited, as a numbered list. Use direct links to official reports or reputable analyses. Example:*  
1. *Organisation/Report title (Year).* [Link](https://example.org)  
2. *Provider tool or dashboard doc.* [Link](https://example.org)

> **Tips**: Prefer recent operator/platform sustainability reports; electricity‑sector analyses (e.g., IEA/EIA); major cloud carbon‑tool docs (AWS CCFT / Google Carbon Footprint / Azure Carbon Optimisation). Match each number to an inline citation in the text like this: `[1]`.

---

## Optional appendix (delete if unused)
- **Figure A1**: *Intensity vs time for two regions with your recommended window highlighted.*
- **Data extraction notes**: *Where you pulled numbers from (page/table), any assumptions.*
- **Glossary (one‑liners)**: *LB, MB, WUE, Scope 1/2/3.*

---

### Formatting hints (delete after drafting)
- Use short paragraphs, bullets, and tables sparingly for clarity.
- Keep units consistent (e.g., gCO₂/kWh; kgCO₂). If you compute anything, show the formula.
- Prefer **location‑based** data for comparisons across regions/times; mention MB only to explain the accounting difference.
- Avoid vague claims (e.g., “green”, “sustainable”) unless backed by a specific metric and citation.
