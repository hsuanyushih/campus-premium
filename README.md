# Campus Premium

## What this site is for

Campus Premium asks how home prices in college towns change with distance to campus. It covers the 11 universities in the College-town home sales dataset. For each campus, it shows:

- the median sale price, the median price per square foot, and the median number of days from listing to contract;
- how sale prices spread out by distance to campus;
- how many sales a given budget would have covered, and what those homes were like.

The audience is anyone comparing college-town housing: prospective buyers, students and families, and researchers.

## Live site

https://hsuanyushih.github.io/campus-premium/

## Data notes

The site reads `data/college_town_home_sales.csv` in the browser and computes every figure from it. No number is typed in by hand.

**Rows left out.** Only sales with a sale price from $10,000 to $5,000,000 inclusive are used everywhere on the site (\"valid prices\"). That leaves out 71 of the 35,442 rows, and 35,371 sales are used. The one exception is Q2, which uses all rows. This is the site's own rule.

**Report questions (Q1 to Q10).** The report at the top of the page answers ten questions. Q1, Q4, Q5 and Q6 use valid prices only. Q2 uses all rows. Q3 compares the two. Q7, Q8 and Q10 use valid prices only, and their typed bedroom counts, prices and budgets are kept inside the valid range. Q9 uses all rows that have a sale date. Q1 to Q6 never use the filter bar; Q7 to Q10 each have their own controls, and none of them uses the filter bar either. Every answer is computed in the browser from the CSV, and the same numbers were checked in a separate Python calculation. The description sheet's city table uses a $1,000 cutoff and reports cities, not universities, so its figures will not match ours line by line. For example, the sheet's Chapel Hill is the city alone, while our UNC figure also includes Carrboro and Pittsboro.

**Explore section (filter bar, map, comparison, table).** One shared filter state drives the key numbers, the campus-area chart, the map, the comparison and the results table. The filter bar covers campus area (default: all campus areas), city, sale year, bedrooms, price, living area (1st to 99th percentile ends), miles to campus, and garage, basement and fireplace (Any, Yes, No, Unknown; a blank value counts as Unknown; garage has no blanks in the data). When a living-area bound is set, sales with a blank or zero living area are left out. The map has two levels. At the default view it shows one marker per campus area, at the median latitude and longitude of that campus's valid sales. Clicking a campus sets the campus filter and shows that campus's city markers, each at the median location of its sales. Clear returns to the campus view. The map and the Campus and City dropdowns stay in sync. The results table lists one row per city under the current filters. The filter settings, map selection, comparison and sort are kept in the page address, and \"Copy link\" copies it. Map tiles are OpenStreetMap standard tiles (tile.openstreetmap.org, maximum zoom 19). OpenStreetMap has no dark style, so in dark mode the tile layer is darkened with a CSS filter; markers and controls keep their colors. The map library is Leaflet 1.9.4 from cdnjs.

**How each figure is defined**

- **Median sale price:** the median of `sale_price` for the university's sales, rounded to whole dollars. The bar chart and the number card use the same figure.
- **Median price per sq ft:** the median of `sale_price` divided by `living_area_sqft`. Sales with a blank or zero living area are left out of this figure only.
- **Median days from listing to contract:** the median of `contract_date` minus `list_date`, in days. Sales missing either date are left out of this figure only. Days from listing to closing are not used.
- **Scatter plot:** one dot per sale. Across is `miles_to_campus`, up is `sale_price`. The price axis stops at the university's 99th percentile, so a few very high sales do not flatten the rest. The page says how many higher-priced sales are not drawn. The dark line is the median price in each half-mile band, drawn only where a band has at least 10 sales.
- **Filter bar:** campus area, city, year sold, bedrooms (exact, or 10 or more) and a price range from $10,000 to $5,000,000 inclusive. It drives the key numbers, the median-by-university chart, the scatter plot and the budget section. Choosing a city sets its campus area. It never changes Q1 to Q6. The scatter plot needs one campus area, so it is hidden when All campus areas is chosen.
- **Budget slider:** from $100,000 to $1,000,000. It shows the share of the sales that match the filters at or under the chosen price, and the medians of living area, bedrooms and distance to campus for those sales. Sales above $1,000,000 are not in the share. These are past sales, not homes for sale today.

**Other points from the description sheet**

- `home_type` is not used, because the sheet says it is unreliable.
- Street addresses are not used as keys. `listing_id` is.
- The figures are as the source reported them. They have not been checked against county records.

## Tools we used

Claude Code, an AI coding agent made by Anthropic, wrote and edited the site under the instructions in `AGENTS.md`. The site is plain HTML, CSS and JavaScript, with no framework or build step. Two fonts come from Google Fonts: Source Serif 4 and EB Garamond. Python was used to recompute the medians, price per square foot, day counts and budget figures separately, to check the figures on the page. A headless Chromium browser, driven by Playwright, was used to test the page. GitHub Pages publishes the repository through `.github/workflows/pages.yml`.

## Citation

College-town home sales dataset, version 1.0 (2026). University of Illinois-Deloitte Foundation Center for Business Emerging Technologies. Data collected March 2026.
