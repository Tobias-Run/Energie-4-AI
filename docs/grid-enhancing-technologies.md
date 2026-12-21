# How much AI demand can the existing grid serve?

**Research note · Germany · December 2026**

A windy hour can help a data center in two ways. Wind farms produce more electricity, and wind
cools overhead conductors, allowing some lines to carry more current. The second benefit reaches
the data center only if the line limits supply to that site and the operator can offer the extra
power when the site can use it.

**GridSim currently makes no estimate of that benefit.** This note describes a test for a future
version. All study results and examples below are outside the simulation and its calibration.
Sources are linked here because no model parameter depends on them.

## What the German evidence supports

[WELT's report on the wind industry association's claim][welt] raised the prospect of moving
50% more energy through German grids. The association's [November 2026 paper, §4.2][bwe] makes
a narrower claim. Weather-based ratings can temporarily raise transmission capacity on individual
overhead lines by up to 50%. The association reports that 19 of 62 German distribution operators
with high-voltage networks use the technique. That count gives each operator equal weight. It
tells us neither the share of line kilometers already covered nor the remaining potential.

The distinction matters for comparisons across Europe. [ACER's 2025 figures][acer] put household
smart meter penetration at 6% in Germany and 94% in France. Those meters tell us little about
how operators monitor a high-voltage corridor. For example, [50Hertz][control] already uses
real-time network data and checks whether the system can withstand the loss of a component.

One of the **grid-enhancing technologies** is dynamic line rating (DLR). It uses local weather
and, where available, conductor measurements to estimate how much current a line
can safely carry. [50Hertz describes gains of up to 30% on suitable lines][dlr]. The benefit can
shrink during hot, still hours. A transformer or switchgear can also become the next constraint.
The [German grid development plan, chapter 4][nep] describes the checks required for each circuit.

### Three different measures of benefit

- **Energy curtailed on one corridor.** [Pant, Hamacher and Tonkoski (2026)][pant] simulated
  one year on a 380 kV export corridor in Schleswig-Holstein. With conservative DLR, curtailed
  generation fell from 87,177 to 3,689 MWh (95.8%). Adding a 21 MW / 70 MWh battery raised the
  reduction to 97.7%. A standalone 173 MW / 254 MWh battery reduced curtailment by 26.2%. The
  scenarios differ in battery size and cost. The percentages alone cannot rank investments.
- **Costs across a modeled system.** [Glaum and Hofmann (2023)][glaum] estimated savings of about
  3% of total system costs in a German scenario with 80% renewable generation and up to 5.5%
  (about €4 billion per year) in a fully decarbonized scenario. Their model also changes investment
  in generation and storage.
- **Observed national curtailment.** [The German regulator's 2025 review][smard] reports
  9,379 GWh of renewable generation curtailed, about 3.5% of renewable output. Transmission
  constraints accounted for roughly 65% of that volume and distribution constraints for 35%.
  Applying the Schleswig-Holstein percentage to this national total would assume that all
  bottlenecks respond like one wind corridor.

None of these quantities measures how many megawatts a grid operator can guarantee at a new
connection. Location can even reverse the effect. A site near the wind farms may absorb power
that would otherwise be curtailed. Increasing export capacity can reduce that local surplus while
helping a site on the receiving side. Counting both sites as users of the same surplus would
double-count the benefit.

## Worked example for a 100 MW site

Consider a hypothetical site with 80 MW of firm grid access and permission to draw another 20 MW
when the network allows. Suppose the full 20 MW is available for 3,000 hours in a year and zero
otherwise. The conditional portion can supply at most **60 GWh** (20 MW × 3,000 h). If eligible
jobs overlap only 1,500 of those hours at full power, the site can use **30 GWh**. Its firm
connection stays at 80 MW in both cases.

Even that 30 GWh may represent work shifted from a different hour or site. To measure additional
demand served, compare completed work and electricity consumption against the same workload
without the conditional connection. A job that must run uninterrupted for six hours cannot use
six isolated one-hour windows unless it can pause and resume.

[ENTSO-E, §§4.3 and 5.2][entsoe] distinguishes conditional connections from the ability of
workloads to adapt. Batch jobs and some training runs can move in time. Tight response deadlines
can limit inference flexibility, and hardware constraints can also restrict large training runs.
This distinction is relevant to [issue #30, B7][b7], which tracks the deferred workload split.

## Where the mechanism would enter GridSim

The [simulation engine][engine] caps new entries to each country's connection pipeline before
splitting them between firm and flexible projects. The annual ceiling in GW per year is
`baseConnectableGwPerYear × (1 + connectionCapacityGrowthPerYear)^(year − 2024) × pipelineTightness`.

[Issue #42][flex] introduced a faster route for flexible projects. The [peak calculation][peak]
also reduces their contribution to national peak load. Neither step computes whether additional
power is available at a particular node in a particular hour. The [model notes][notes] explain
why changing connection speed can shift demand between countries while barely moving the EU total.

A line rating in MW, an annual flow of new connections in GW per year and cross-border transfer
capacity describe different constraints. Multiplying the national ceiling or every border's
capacity by 1.5 would conflate them. A one-time improvement to a line also cannot be treated as
a recurring annual growth rate.

## A test that separates grid operation from flexible computing

Start with an hourly network study of one wind-export corridor and a site on each side. Include
equipment and monitoring already in service in the baseline. Hold the workload, weather, site
candidates and reliability standard fixed across cases. Repeat the comparison for several weather
years, including low-wind periods at peak demand.

1. **Build more.** Reinforce the binding line or substation. Record commissioning dates, costs
   and additional firm MW at each site.
2. **Use the existing network more effectively.** Enable DLR on eligible circuits. Test dynamic
   transformer ratings and [power flow control][flow] separately. Monitoring supplies information.
   Only a change in safe operation can release capacity.
3. **Shift computing.** Keep grid assets and ratings unchanged. Allow eligible jobs to move within
   their deadlines under a flexible connection agreement.
4. **Combine operations and computing.** Repeat case 2 with the flexibility from case 3. Compare
   the combined gain with each individual gain to detect overlapping benefits.

Record firm MW, conditional MW by hour, longest interruption, curtailed generation, unserved
work and annualized cost. Keep deferred jobs in the workload until completed or missed. Report
the effect on the connection date separately from the electricity ultimately delivered.

For an annual GridSim sensitivity, carry forward only the incremental deliverable energy and any
independently verified change in firm connection capacity. Account for gains already included in
the connection-growth assumption or the flexible route. With no eligible bottleneck, the DLR
effect should be zero. With no usable overlap, conditional capacity should add zero served energy.

**The decisive comparison is geographic.** Report Germany's change alongside the EU-27 total,
the country-by-country shifts and the remaining queue. If the only changes are a 1 TWh gain in
Germany and a 1 TWh loss in another member state, the result is relocation. An earlier
connection is a timing gain. Only additional work served across the EU over the same horizon
supports a claim that Europe can run more AI workloads.

[welt]: https://www.welt.de/wirtschaft/article6b28c2828046f03a1d38f560/windkraft-ganz-europa-lacht-ueber-deutschland-weil-wir-wirklich-die-duemmsten-netze-haben.html
[bwe]: https://www.wind-energie.de/fileadmin/datensaetze/dokumente/publikationen/positionspapiere/2026/2026-11-06_BWE_Positionspapier_Verteilnetzpaket.pdf#page=9
[acer]: https://aegis.acer.europa.eu/chest/dataitems/1305/view
[control]: https://www.50hertz.com/de/Netz/Systemfuehrung/Netzfuehrung
[dlr]: https://www.50hertz.com/xspProxy/api/staticfiles/50hertz-client/dokumente/netz/witterungsabhaengiger%20freileitungsbetrieb%20wafb/50hertz_faltblatt_wafb_web.pdf
[nep]: https://www.netzentwicklungsplan.de/sites/default/files/2026-05/NEP_2037_2045_V2025_2_Entwurf_3.pdf#page=105
[pant]: https://portal.fis.tum.de/de/publications/dynamic-line-rating-and-residual-congestion-implications-for-stor/
[glaum]: https://www.sciencedirect.com/science/article/abs/pii/S0306261923005639
[smard]: https://www.smard.de/page/home/topic-article/216804/219906/massnahmenvolumen-im-gesamtjahr-stabil
[entsoe]: https://eepublicdownloads.blob.core.windows.net/public-cdn-container/clean-documents/Reports/2026/ENTSO-E_Data_Centres_260520.pdf#page=18
[b7]: https://github.com/Tobias-Run/Energie-4-AI/issues/30
[engine]: ../packages/sim-core/src/engine.ts
[flex]: https://github.com/Tobias-Run/Energie-4-AI/issues/42
[peak]: ../packages/sim-core/src/modules/stressAdequacy.ts
[notes]: model-notes.md#flexibility-bought-a-lower-flag-and-nothing-else-issue-42
[flow]: https://cinea.ec.europa.eu/innovation-and-emerging-technologies_en
