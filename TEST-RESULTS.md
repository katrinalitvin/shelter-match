# Shelter Match: Test Results

**App link:** https://claude.ai/artifact/BktnugfngeFknZzxm2SLqx
**Local file:** shelter-match.html (open it in any browser)
**Tested on:** December 7, 2026, Chromium-based browser, desktop (800px) and phone (375px) widths

| # | Test from the checklist | Result | What I saw |
|---|---|---|---|
| 1 | App opens with all sample pets and correct stats | Pass | 30 pets, 15 shelters, 15 states shown; "30 of 30 pets" |
| 2 | Choosing a state shows only that state's pets | Pass | Texas shows 2 pets (Tex and Luna, both from Lone Star Second Chances, Austin) |
| 3 | Animal, Age, Size, Good-with-kids filters narrow results and the count updates | Pass | Cat + Good with kids shows "12 of 30 pets" |
| 4 | Search box filters by name, breed, city, or shelter | Pass | "asheville" shows Hazel and Smokey (Blue Ridge Animal Shelter) |
| 5 | Clear filters shows all pets again | Pass | Back to "30 of 30 pets", filters reset |
| 6 | Clicking a card opens details with shelter contact; Close and Escape close it | Pass | Hazel's panel shows description, fee $140, address, phone, email; Escape closes it |
| 7 | Heart adds a pet to Favorites and the tab count increases | Pass | Saved Huck and Smokey; tab reads "Favorites (2)"; Favorites tab lists exactly those two |
| 8 | Favorites survive a page refresh | Pass | After reload the tab still reads "Favorites (2)" |
| 9 | Sorting by Name and by Lowest fee reorders cards | Pass | Lowest fee: Smokey ($20), Juniper ($25), Rufus ($40), Willa ($50). Name: Aspen, Barnaby, Birdie, Biscuit |
| 10 | Layout works at phone width with no horizontal scrolling | Pass | At 375px wide the page width equals the viewport; filters stack into two columns, cards into one |

**Note:** When the HTML file is opened directly as a `data:` URL (some preview tools do this), browser storage is disabled, so favorites work during the session but are not remembered after a refresh. Opened normally (from a web server or the published link) favorites persist.
