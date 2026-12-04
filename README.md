# US Water Damage, Hard-Freeze Pipe Risk, and FEMA Flood Claims Dataset (269 Cities, 51 States)

Open **CC BY 4.0** public dataset maintained by [WaterDamageRepair.Now](https://waterdamagerepair.now/), combining federal climate normals, housing age, regional price levels, and flood insurance payout records across the United States.

- **Interactive Restoration Cost Calculator:** [waterdamagerepair.now/calculator](https://waterdamagerepair.now/calculator)
- **269-City Frozen & Burst Pipe Risk Database:** [waterdamagerepair.now/frozen-pipes](https://waterdamagerepair.now/frozen-pipes)
- **Archived Zenodo DOI:** [10.5281/zenodo.24709981](https://doi.org/10.5281/zenodo.24709981)

## Files in this Repository

1. `data/us-cities-hard-freeze-pipe-risk.csv` (269 rows): Every US city of 100,000+ residents (Census Vintage 2024) with NOAA NCEI 1991-2020 U.S. Climate Normals (average nights/year below 32F, 20F, 10F, and 0F; median first and last 20F hard-freeze dates), Census ACS 2020-2024 housing age and home value, and BEA 2024 Regional Price Parities (RPP) cost multipliers.
2. `data/us-states-fema-flood-claims.csv` (51 rows): State-level OpenFEMA National Flood Insurance Program (NFIP) redacted claim counts, cumulative and 10-year paid totals, median claim payout, active flood policies, and FEMA water and winter disaster declarations since 2000.

## Top 20 US Cities by Annual Hard-Freeze Nights (<= 20F)

Pipes in unheated spaces face elevated freeze and burst risk below 20F outdoor temperature.

| City | Population (2024) | Nights <= 20F / yr | Typical 20F Season | Median Year Built | Homes Pre-1970 | BEA RPP (US=100) |
| --- | ---: | ---: | --- | ---: | ---: | ---: |
| [Fargo, ND](https://waterdamagerepair.now/water-damage-restoration/fargo-nd) | 136,285 | 107.6 | 10-31 to 04-11 | 1991 | 24% | 90.9 |
| [Sioux Falls, SD](https://waterdamagerepair.now/water-damage-restoration/sioux-falls-sd) | 209,289 | 90.4 | 11-04 to 04-04 | 1993 | 25% | 90.6 |
| [Rochester, MN](https://waterdamagerepair.now/water-damage-restoration/rochester-mn) | 123,624 | 86.4 | 11-05 to 04-02 | 1989 | 29% | 90.8 |
| [Pueblo, CO](https://waterdamagerepair.now/water-damage-restoration/pueblo-co) | 111,166 | 84.1 | 11-04 to 03-27 | 1965 | 55% | 91.8 |
| [Minneapolis, MN](https://waterdamagerepair.now/water-damage-restoration/minneapolis-mn) | 428,579 | 81.8 | 11-13 to 03-29 | 1951 | 64% | 104.8 |
| [St. Paul, MN](https://waterdamagerepair.now/water-damage-restoration/saint-paul-mn) | 307,465 | 80.5 | 11-12 to 03-28 | 1952 | 68% | 104.8 |
| [Green Bay, WI](https://waterdamagerepair.now/water-damage-restoration/green-bay-wi) | 106,311 | 76.1 | 11-17 to 03-29 | 1971 | 48% | 93.1 |
| [Madison, WI](https://waterdamagerepair.now/water-damage-restoration/madison-wi) | 285,300 | 71.4 | 11-13 to 03-30 | 1980 | 38% | 97.3 |
| [Lincoln, NE](https://waterdamagerepair.now/water-damage-restoration/lincoln-ne) | 300,619 | 68.7 | 11-08 to 03-27 | 1982 | 34% | 91.6 |
| [Colorado Springs, CO](https://waterdamagerepair.now/water-damage-restoration/colorado-springs-co) | 493,554 | 68.1 | 11-04 to 04-01 | 1986 | 23% | 100.7 |
| [Ann Arbor, MI](https://waterdamagerepair.now/water-damage-restoration/ann-arbor-mi) | 122,925 | 63.9 | 11-10 to 04-02 | 1971 | 48% | 100.9 |
| [Joliet, IL](https://waterdamagerepair.now/water-damage-restoration/joliet-il) | 151,837 | 61.7 | 11-12 to 03-24 | 1985 | 39% | 103.6 |
| [Greeley, CO](https://waterdamagerepair.now/water-damage-restoration/greeley-co) | 114,363 | 61.7 | 11-06 to 03-26 | 1985 | 27% | 100.2 |
| [Denver, CO](https://waterdamagerepair.now/water-damage-restoration/denver-co) | 729,019 | 61.5 | 11-06 to 03-29 | 1975 | 44% | 105.8 |
| [Aurora, CO](https://waterdamagerepair.now/water-damage-restoration/aurora-co) | 403,130 | 61.5 | 11-06 to 03-29 | 1985 | 14% | 105.8 |
| [Thornton, CO](https://waterdamagerepair.now/water-damage-restoration/thornton-co) | 146,689 | 61.5 | 11-06 to 03-29 | 1997 | 9% | 105.8 |
| [Arvada, CO](https://waterdamagerepair.now/water-damage-restoration/arvada-co) | 121,873 | 61.5 | 11-06 to 03-29 | 1979 | 27% | 105.8 |
| [Westminster, CO](https://waterdamagerepair.now/water-damage-restoration/westminster-co) | 115,302 | 61.5 | 11-06 to 03-29 | 1987 | 13% | 105.8 |
| [Rockford, IL](https://waterdamagerepair.now/water-damage-restoration/rockford-il) | 147,486 | 61.1 | 11-19 to 03-21 | 1963 | 60% | 92.2 |
| [Aurora, IL](https://waterdamagerepair.now/water-damage-restoration/aurora-il) | 180,710 | 59.8 | 11-21 to 03-20 | 1987 | 32% | 103.6 |

## Top 15 US States by Cumulative FEMA NFIP Flood Payouts

| State | Total NFIP Claims | Total Paid (USD) | Median Claim Paid (USD) | FEMA Water Disasters (since 2000) |
| --- | ---: | ---: | ---: | ---: |
| LA | 485,780 | $20,740,734,453 | $57,237 | 50 |
| FL | 450,534 | $19,359,844,768 | $59,866 | 67 |
| TX | 394,261 | $17,372,487,327 | $70,000 | 39 |
| NJ | 203,382 | $6,272,761,276 | $17,399 | 23 |
| NY | 175,646 | $5,698,100,333 | $15,768 | 43 |
| MS | 64,610 | $3,080,180,231 | $15,543 | 52 |
| NC | 109,642 | $2,271,553,711 | $17,587 | 34 |
| PA | 77,117 | $1,430,763,957 | $14,984 | 23 |
| AL | 44,897 | $1,184,064,538 | $14,266 | 47 |
| SC | 49,637 | $1,032,235,925 | $16,392 | 24 |
| MO | 51,304 | $966,063,569 | $22,632 | 48 |
| CA | 53,656 | $761,204,472 | $22,493 | 32 |
| VA | 50,668 | $749,990,445 | $14,884 | 29 |
| IL | 52,917 | $581,731,169 | $10,402 | 19 |
| CT | 29,721 | $550,634,484 | $14,559 | 20 |

## Homeowner & Research Guides

- [Hard-Freeze Dates Across 269 US Cities](https://waterdamagerepair.now/blog/hard-freeze-dates-us-cities)
- [Burst Pipe: Should You Call a Plumber or a Water Damage Restoration Company First?](https://waterdamagerepair.now/blog/plumber-vs-water-damage-restoration-company)
- [Does Homeowners Insurance Cover Frozen and Burst Pipes?](https://waterdamagerepair.now/blog/does-homeowners-insurance-cover-frozen-burst-pipes)
- [Commercial Dehumidifier vs. Hiring a Restoration Crew: Cost Breakdown](https://waterdamagerepair.now/blog/water-damage-dehumidifier-rental-vs-buying-cost)

## Primary Federal Sources

- **NOAA NCEI** U.S. Climate Normals (1991-2020), nearest first-order station normals.
- **U.S. Census Bureau** Vintage 2024 Population Estimates and ACS 2020-2024 5-Year Estimates.
- **Bureau of Economic Analysis (BEA)** 2024 Regional Price Parities (all items, MSA level).
- **FEMA / OpenFEMA** Redacted NFIP Claims and Disaster Declarations Summaries.

## License & Citation

Released under **CC BY 4.0**. If you use this dataset in journalism, research, or software, please cite `WaterDamageRepair.Now` (DOI: `10.5281/zenodo.24709981`) and link to `https://waterdamagerepair.now/frozen-pipes`.
