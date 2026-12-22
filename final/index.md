# How Close Are Pickleball Courts to Homes?

Paul Mastaj, Command Line GIS, Rutgers, Fall 2026

Pickleball is loud and a lot of courts sit right next to where people live. Cities that write rules for it often keep courts [250, 350 or 500 feet](https://acoustics.org/tag/setback/) from homes. I play in Hudson County and I'm developing a pickleball park platform, so I wanted to know how many people already live that close to a public court. I compared Hudson County, NJ with Manhattan and Broward County, FL.

**About 19,500 people in the three counties live within 500 feet of a court on my map, and almost three out of four of them are in Manhattan.** Broward has more than four times as many courts as Manhattan, but far fewer people live next to them.

| County | Court sites | Residents | Within 500 feet | Share |
|---|---|---|---|---|
| Hudson | 9 | 724,854 | 2,787 | 0.38% |
| Manhattan | 11 | 1,694,251 | 14,058 | 0.83% |
| Broward | 30 | 1,944,375 | 2,644 | 0.14% |

## Where the courts are

![Courts and population density in the three counties](map1_density.png)

Darker purple means more people per square mile. Manhattan is dark almost everywhere, so most courts there have a lot of neighbors. Broward has the most courts by far, but they're spread out across lower-density areas. The big hatched area on its west side is mostly the Everglades, where so few people live that the Census estimate isn't reliable.

## Which courts have the most neighbors

| Park | County | Courts | Residents within 500 feet |
|---|---|---|---|
| Stuyvesant Town and Peter Cooper Village | Manhattan | 5 | 3,260 |
| St. Vartan Park | Manhattan | 4 | 2,542 |
| William E. Passannante Ballfield (painted on a ballfield) | Manhattan | 5 | 2,479 |
| Riverside Park South | Manhattan | 3 | 1,620 |
| Carl Schurz Park | Manhattan | 3 | 1,371 |

![Median household income and residents within 500 feet](map2_income.png)

The seven sites with the most neighbors are all in Manhattan. The highest in Hudson is 14th Street Viaduct Park in Hoboken (about 1,115 people), and the highest in Broward is City Centennial Park in Oakland Park (about 240). The middle Manhattan site has about 1,361 people within 500 feet, compared with 194 in Hudson and 87 in Broward. The courts in Riverside Park and Central Park have nobody that close, since there's enough park around them to work as a buffer.

## Does the 500-foot cutoff matter?

Residents within each distance of a court:

| County | 250 ft | 350 ft | 500 ft | 1,000 ft |
|---|---|---|---|---|
| Hudson | 541 | 1,161 | 2,787 | 17,592 |
| Manhattan | 2,403 | 5,482 | 14,058 | 71,365 |
| Broward | 506 | 1,120 | 2,644 | 14,561 |

It matters a lot. Across all three counties it's about 3,500 people at 250 feet, 19,500 at 500 feet and 103,500 at 1,000 feet. Manhattan has the most at every distance.

## Does income matter?

Dense places have more people near everything, so I split each county's tracts by density first and then by income. This is the share of people in each group who live within 500 feet of a court.

| County | Tracts | Lower income | Higher income |
|---|---|---|---|
| Hudson | Denser half | 0.00% | 0.49% |
| Hudson | Less dense half | 0.31% | 0.75% |
| Manhattan | Denser half | 0.00% | 1.61% |
| Manhattan | Less dense half | 0.54% | 1.26% |
| Broward | Denser half | 0.08% | 0.14% |
| Broward | Less dense half | 0.16% | 0.16% |

I wanted to know if courts in lower-income areas are more likely to sit right next to homes. In Hudson and Manhattan it's the other way around, even after splitting by density. Broward is close to even. There are only 9 court sites in Hudson and 11 in Manhattan though, so one new court could change this.

## Explore the map

Hover over a court for its name and click it for the details. The buttons jump between counties. Turn on density or income in the box at the top right.

<iframe src="courts_map.html" width="100%" height="600"></iframe>

[Open the map on its own page](courts_map.html)

## About the data

### Courts
Most of the courts come from my own park list for Battle of the Parks, the pickleball league I run (41 parks in these three counties, exported Dec 21, 2026, counting three in Broward I'd researched but don't list on the site). My pins are on the actual courts. In Assignment 6 a geocoded address landed about 1 km from the courts, which is useless with a 500-foot circle.

To catch courts I don't have, I added OpenStreetMap, which is mapped by volunteers. I merged courts that were close together and dropped the ones already on my list. That added 9 parks. My list was a JavaScript file and OpenStreetMap was JSON, so I saved both as GeoJSON.

### Census
Population by block is from the 2020 Census. Population and median household income by tract are from the 2020-2024 American Community Survey. Both came from the Census Bureau's API as JSON and I joined them to the Census boundary shapefiles by GEOID.

### Who lives within 500 feet
I drew a 500-foot buffer around each court site and cut the Census blocks with it. If a quarter of a block is inside the circle, I counted a quarter of its people. For the county totals I merged overlapping circles so nobody is counted twice. 500 feet is just the cutoff I picked, not a noise rule.

### Problems with the data
- Some courts are missing, mostly in Broward. Most OpenStreetMap courts don't say if they're public and a lot of the Broward ones are in condo and gated communities, so I only kept courts in or next to a named park. Volunteer Park and Deicke Park in Plantation have courts on the city's list, but I didn't have a good location for them.
- Two of the Manhattan sites, Howard Bennett and Passannante, are shared with other sports. I counted them because pickleball gets played there.
- People aren't spread evenly across a block, so these are estimates.
- The circles start at the middle of the courts, so they come up short at big sites like Plantation Central Park (17 courts).
- The block counts are from 2020 and the income data covers 2020-2024.
- Hatched tracts have a CV of 40 or more, or an income at the Census cap of $250,001: 33 tracts on the income map and 2 on the density map. Gray means no estimate or no residents.

How the two court lists compare:

| County | My league parks | Also in OpenStreetMap | Added from OpenStreetMap |
|---|---|---|---|
| Hudson | 6 | 1 | 3 |
| Manhattan | 9 | 3 | 2 |
| Broward | 26 | 6 | 4 |

## Where this led

I run [Battle of the Parks](https://battleoftheparks.org), where players represent the park they play at. After the mapping weeks in this class I started building an interactive court map for the site which will go live in the coming weeks. I host my own basemap and placed court locations from public aerial photos (mainly USDA but also higher quality State or County images if they are free use).

---

I used what we learned in class and also used AI to assist / save time.
