# Agent log

Add a dated entry each time you work with your AI coding agent, with the newest entry at the bottom. Each entry records what you asked the agent, what it produced, and what you checked or changed. Paste your key prompts in exactly as you typed them. Include at least one time the agent got something wrong, and how you caught it.

Copy this outline for each entry:

```markdown
## YYYY-MM-DD: What you worked on

- **Asked:** "Paste your prompt here."
- **Agent produced:** What it made or changed.
- **Checked or changed:** How you checked it, and what you fixed.
```

## 2026-11-11: First version of the Campus Premium page

- **Asked:** "Read AGENTS.md and docs/data_description_sheet.md first. Then replace the placeholder index.html with a page titled “Campus Premium” that shows the median sale price for each of the 11 universities as a bar chart, computed from data/college_town_home_sales.csv. Exclude sales under $10,000 and state that rule on the page. Round prices to whole dollars. Use plain HTML, CSS and JavaScript. Do not edit any files in data/."
- **Agent produced:** An `index.html` that reads the CSV in the browser, excludes sales under $10,000, states that rule on the page, and draws a sorted bar chart of medians.
- **Checked or changed:** The agent compared all 11 medians with a separate Python calculation, and they matched. It also tested the page in a headless browser: no errors, and no horizontal scroll at phone width. No file in `data/` was changed.

## 2026-11-11: Dropdown, scatter plot, number cards and budget slider

- **Asked:** I approved the agent's plan, then asked for this layout:
  - "上方放下拉選單或按鈕，可以切換 11 所大學，預設停在 UIUC"
  - "主圖是散點圖或地圖，橫軸是離校距離，縱軸是價格"
  - "旁邊放幾個數字卡片，顯示這所大學的中位數房價、坪價和平均幾天賣掉"
  - "最下面放一個預算滑桿：「用 $300K 在這裡大概能買到什麼」類似這樣的互動"
- **Agent produced:** A university dropdown (default UIUC), a scatter plot of distance against price with a median line and hover details, three number cards, and a budget slider from $100,000 to $1,000,000. Each part was added in its own pull request or commit.
- **Checked or changed:** The agent checked the figures for UIUC, Davis and Florida against a separate Python calculation. I reviewed the chart screenshots it sent.
- **What the agent got wrong:** The agent used 坪, a Taiwanese unit, in the number card and the budget text without asking. I caught it because the page is in English, and I wrote: "不是不能有中文字啊，為什麼有「坪」？？？". I chose option A, which switched the figures to "sq ft" in a later pull request.

## 2026-11-12: Restyling the page and the title

- **Asked:** "好，照計畫做，從大學下拉選單開始。" and later "我覺得這邊的設計可以再更像title一點，然後我要滑鼠滑過去有陰影". I also asked for "美化風格我要溫暖配色，我想呈現有舒卷氣息的感覺，有哈佛的那種感覺", and then "下方一條細金線 不要細金線，其他照舊".
- **Agent produced:** A warm cream and crimson palette, a serif title, side-by-side number cards and a hover shadow on the cards. The agent also made four title options as images. I chose option 2 and asked for EB Garamond.
- **Checked or changed:** The agent tested the layout at desktop and phone widths, and confirmed the hover shadow and that every figure still matched the earlier numbers. I reviewed the screenshots it sent.

## 2026-11-13: README and cleanup

- **Asked:** "可以幫我寫readme的部分嗎", then "幫我改" for the template sections, and "自己一個人做的" when asked about "Who did what".
- **Agent produced:** The README's purpose, live link, data notes (including the $10,000 rule and how each figure is defined), and tools used. I also removed the template sections "Start here" and "Who did what".
- **Checked or changed:** The agent checked the README figures against the code and the earlier numbers. I still need to check the GitHub homepage.
- **What the agent got wrong:** The agent pushed the README to a new branch, `claude/readme-campus-premium`, instead of the designated branch. I caught it when I asked "我不懂為什麼分支不對". The agent then moved the commit to the correct branch after I gave permission, and I deleted the stray branch on GitHub.

## 2026-12-10: Final-project rounds: Insights, theme, design rounds 1 to 3, README

- **Asked:** "Go ahead. Two small notes: put Insights before Data and methods (order: Q1–Q10, Explore, Insights, Data and methods, footer). The theme button at the top right is fine; give it a sun/moon icon, an aria-label, and the same hover and focus styles as the other buttons."
- **Agent produced:** A light/dark toggle in the header (saved in the browser, defaulting to the system setting), an Insights section, and a Data and methods section. Each was its own pull request (#17, #18). Later pull requests changed the Insights section: computed numbers, a city table that collapses on phones, a dumbbell chart with a dollar axis, and the coding-agent note. Design rounds 1 to 3 changed fonts, colours, chart titles, controls, loading and empty messages, and this README and log.
- **Checked or changed:**
  - I checked each figure in the Insights section against a separate Python calculation, and I compared the Q1–Q10 answer text with a saved copy after each round. The answers did not change.
  - I tested every round at 390 px and 1440 px, light and dark, and at 768 px in round 3, and I looked at the screenshots before opening each PR.
- **What the agent got wrong, and how it was caught:**
  - The theme button did nothing while the data was still loading, and it never worked if the data failed to load. You caught this in your test of PR #17, and I bound the button at page load.
  - The Insights table at 390 px squeezed the numbers into single-character lines. I caught this from my own phone-width screenshot, and I changed the table to stacked blocks.
  - The Q3 column labels overlapped at phone width, and a shared filter rule made the select arrows repeat across the box. Both came from screenshots I took before the PRs.
  - The first Athens sentence said "more than $100 million". The computed sum is $104.6 million. You asked for the exact figure, and I changed the sentence.
  - In a price-rule note I wrote that Q7 takes typed prices. Q7 only takes a bedroom count, so I corrected the text to name Q8 and Q10.
