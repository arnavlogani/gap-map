# PanRelief · Gap Map

**Where on Long Island is food needed most, and how do we get it there?**

**Live:** [panrelief.com/gap-map](https://panrelief.com/gap-map)

**Problem.** For six years, PanRelief, a 501(c)(3), decided where food went through personal networks. Donors gave to the pantry closest to them, not the one that needed it most.

**What I built.** Gap Map, a Palantir Foundry Workshop app. It ranks all 175 ZIP code areas in Nassau and Suffolk counties by modeled food need. It then routes donors to a real food pantry near them that can use what they have.

**Impact.** The Gap Map showed that the town next to where our donors were giving had 4.5x the food insecurity, so we drove 3 extra miles and delivered 300 lbs of food there. [Details below.](#impact)

> **Authorship.** I did every line of code, design decision, modeling choice, dataset selection, transformation and piece of problem decomposition in this repo by hand. Claude helped write the markdown files, and Palantir's AI FDE helped build the Workshop app in Foundry. 

![Need map](4-workshop/images/need-map.png)

---

## Impact

Donors in Melville were giving to a pantry in an area the Gap Map rates need class 2. The Gap Map showed that Wyandanch, the next town over, is need class 5. So for PanRelief's week-long drive with the Asa'Mai Hindu Temple (Oct 2026), we drove 3 extra miles and delivered its **300 lbs of food** to a place **4.5x more food insecure**.

<table>
<tr>
<td>

| | Melville (11747) | Wyandanch (11798) |
|---|---|---|
| Need class | 2 | 5 (highest) |
| Adults food insecure | 7.0% (1,154) | 31.7% (3,987) |

</td>
<td width="260" align="center">
<img src="images/gap-map-drive.jpg" width="240" alt="Gap-map directed drive"><br>
<em>Gap-map directed drive.</em>
</td>
</tr>
</table>

---

## Need map

Every ZIP Code Tabulation Area (ZCTA) is shaded by **need class**, from 1 (lowest) to 5 (highest). Each class is a fifth of Long Island. The class comes from one score that blends two kinds of evidence:

- **Survey (60%):** CDC PLACES modeled food-insecurity rate.
- **Census (40%):** seven ACS indicators: SNAP, poverty, child poverty, senior poverty, income, housing burden, no vehicle.

The panel on the left shows how much of Long Island each source covers: PLACES 171 / 175, ACS 169 / 175.

**Low confidence is marked.** A warning icon flags the 20 ZCTAs where data is thin or the two sources disagree. These health checks were done in "1-modeling" code.

### Filter

Pick a need class, a confidence level, or a ZCTA. The facet counts update as you filter: here, the 25 highest-need areas whose estimates are solid.

| Highest need | Highest need, confident only |
|---|---|
| ![Highest need](4-workshop/images/need-filter-highest.png) | ![Cross-filtered](4-workshop/images/need-filter-cross.png) |

---

## ZIP code data view

Click any ZCTA to open its full breakdown.

**Headline and data health.** The page shows the need class, the estimated number of food-insecure adults, the share of adults, and a confidence verdict. Four checks back that verdict, all outlined in 1-modeling

- Enough adults (500 or more)
- A survey estimate exists
- At least 4 of the 7 Census indicators are present
- The two sources agree (Z-score gap under 1.5)

![Data view](4-workshop/images/data-view.png)

When checks fail, the page says so. Brentwood (11717) is in the highest-need class, but its Census data was suppressed after a 2020 collection error:

![Low confidence](4-workshop/images/data-view-low-confidence.png)

**How the score was built.** The data view breaks the score down four ways:

- **Components:** the direct and indirect z-scores.
- **Distribution:** where this ZCTA's score falls among all of Long Island's.
- **Direct vs. indirect:** each ZCTA's two z-scores plotted against each other, with the ±1.5 agreement band.
- **Scale:** the number of food-insecure adults against the rate.

![Charts](4-workshop/images/data-view-charts.png)

**Every indicator** is shown as its z-score next to its raw value:

![Indicators](4-workshop/images/data-view-indicators.png)

---

## Supply: where should my food go?

The supply side is for donors. It takes three inputs:

1. **Your home:** a street address.
2. **Your distance:** how many miles you'll travel.
3. **Your pantry:** what you have to give, in plain text.

The map shows all 412 Long Island food pantries over the need layer, from [map.thefoodpantries.org](https://map.thefoodpantries.org). It draws your search radius. AIP then matches what you have against what each pantry in range is short of, stars the best pantry, and tells you what to bring.

| Pantries over need | Address and radius |
|---|---|
| ![Start](4-workshop/images/supply-start.png) | ![Radius](4-workshop/images/supply-radius.png) |

![Recommendation](4-workshop/images/supply-recommendation.png)

Tighten the radius and the recommendation changes. It sends only what that pantry needs:

![3-mile recommendation](4-workshop/images/supply-recommendation-3mi.png)

*Pantry locations are real. Stock levels are illustrative.*

---

## How it was built

| | |
|---|---|
| [**1 · Modeling**](1-modeling/) | Turning public data into one need score per ZCTA: z-scores, weights, sensitivity tests, null rules |
| [**2 · Transformations**](2-transformations/) | Python preprocessing and Foundry Pipeline Builder graphs |
| [**3 · Ontology**](3-ontology/) | ZCTA for need; Pantry, Search area, Pantry in range, Recommendation for supply |
| [**4 · Workshop**](4-workshop/) | How the app is put together, widget by widget |

**Stack:** Palantir Foundry (Pipeline Builder, Ontology, Workshop, Map), Python (pandas, geopandas, requests).

**Data:** public sources only. Each is linked in [Modeling](1-modeling/#sources). Nothing below ZIP code area level, and no household-level data. Data files are not committed.
