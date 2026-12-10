# Campus Premium

## What this site answers

Campus Premium asks how home prices in college towns relate to distance from campus. It uses 35,442 home sales around 11 universities in 18 cities and towns, collected in March 2026 from public property listings. The page has three parts:

- **Ten questions (Q1 to Q10).** A report at the top answers ten questions, for example which city has the highest median sale price, which campus area has the highest tax-to-price ratio, and how far from campus the homes a budget buys are. Each answer is written from the data, and each chart shows the same figures.
- **Explore the sales.** A filter bar (campus area, city, year, bedrooms, price, living area, miles to campus, garage, basement and fireplace) drives the key numbers, a two-level map, a sale-price scatter plot, a budget section, a side-by-side comparison and a sortable table of cities. "Copy link" copies the filter settings.
- **Insights and data quality.** Two short notes: one on impossible sale prices and how the site handles them, and one on building the site with a coding agent.

The audience is anyone comparing college-town housing: prospective buyers, students and families, and researchers.

## Live site

https://hsuanyushih.github.io/campus-premium/

## Data rules

The site reads `data/college_town_home_sales.csv` in the browser and computes every figure from it. No number is typed in by hand.

- **Valid prices.** Only sales with a sale price from $10,000 to $5,000,000 inclusive are used across the site ("valid prices"). That leaves out 71 of the 35,442 rows, so 35,371 sales are used. Q2 and the all-rows ranking in Q3 use all rows, because those questions measure what the extreme prices do. Q9 counts every row with a sale date, because the price rule does not apply to it. Amounts typed into Q8 and Q10 are kept within the same range.
- **Medians.** Prices and days on market are medians, rounded to whole dollars, unless a question asks for a mean. Q2 is the one question that compares a mean with a median.
- **Cities and campus areas.** A city is its city name and state together, for example Champaign, IL. A campus area is the `university` column.
- **Days on market.** `contract_date` minus `list_date`, in days, for rows where both dates are filled. A blank date is not treated as zero. `sale_date` minus `list_date` is not used, because it also counts the time to close.
- **Year and month.** Both come from `sale_date`.
- **Blank values in the filters.** Living area: once a living-area range is narrowed, sales with a blank or zero living area are left out. Basement and fireplace: a blank means not reported; a Yes or No choice leaves blanks out, and Unknown shows only the blank sales. Garage: `has_garage` has no blanks.
- **Rows and keys.** `listing_id` identifies each row. Rows are never removed because they share an address, since several units can share one street address; `parcel_number` tells them apart.
- **Q6 tax rule.** A row is kept only when `tax_annual_amount` is filled, above 0, and below 10% of the sale price. The ratio is the sum of tax divided by the sum of sale price for each campus area.
- **Map.** At the default view, one marker per campus area, at the median location of that campus's valid sales. Clicking a campus shows its city markers. Map tiles are OpenStreetMap standard tiles; in dark mode the tile layer is darkened with a CSS filter.
- **Figures as reported.** The figures are as the source reported them. They have not been checked against county records, and the addresses, parcel numbers and assessed values may differ from county files.

## How it was built

The site was built with Claude Code on the web, an AI coding agent made by Anthropic. The agent wrote and edited the site under the instructions in `AGENTS.md`, and each change was made in a pull request that the author reviewed and merged. The site is plain HTML, CSS and JavaScript, with no framework or build step. Fonts come from Google Fonts: Inter for body text, Source Serif 4 for headings, and EB Garamond for the page title. The map uses Leaflet 1.9.4 from cdnjs. Python was used to recompute the medians, means, price per square foot, day counts and budget figures separately, to check the figures on the page. A headless Chromium browser, driven by Playwright, was used to test the page at phone, tablet and desktop widths. GitHub Pages publishes the repository through `.github/workflows/pages.yml`.

`docs/data_description_sheet.md` describes the data. `AGENT_LOG.md` records the prompts and checks for the project.

## Citation

College-town home sales dataset, version 1.0 (2026). University of Illinois-Deloitte Foundation Center for Business Emerging Technologies. Data collected March 2026.
