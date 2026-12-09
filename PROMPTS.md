# AI App Assignment: Shelter Pet Finder App

**AI platform used:** Claude (Anthropic)
**Topic chosen:** An app that helps people across the country find a dog or cat to adopt from animal shelters: "Shelter Match"

The assignment asked for two prompts:
1. A prompt that asks the AI to *generate the prompt* that will build the app.
2. The generated prompt, which was then used to *build the app*.

---

## Prompt 1 (what I typed into Claude to get the app prompt)

> Act as an expert prompt engineer. I am a student and I want to build a simple
> web app using an AI tool, but I don't know how to write a good prompt for it.
>
> The app I want helps people anywhere in the country **find a dog or cat to
> adopt from an animal shelter**. People should be able to search adoptable
> pets by state, type of animal, age, and size, see the pet's details and the
> shelter's contact info, and save the pets they like.
>
> Please write one detailed, copy-and-paste-ready prompt that I can give to an
> AI assistant so that it builds the complete, working app in one response.
> The prompt you write must:
> - Describe the app's purpose and who it is for.
> - List the exact features the app must have (keep it simple but useful).
> - Set technical rules: one single HTML file with inline CSS and JavaScript,
>   no backend, no sign-in, works on a phone and a laptop, and saves the user's
>   favorites in the browser so they are not lost on refresh.
> - Ask for a clean, modern design with a light and dark mode.
> - Ask the AI to include realistic sample pets from shelters in different
>   states so the app is not empty on first open.
> - Include a short checklist of tests I should run to confirm the app works.
>
> Output only the final prompt, nothing else.

---

## Prompt 2 (the prompt Claude generated; I then pasted it back to build the app)

> You are a senior front-end developer. Build a complete, working web app
> called **"Shelter Match"** that helps people across the United States find a
> dog or cat to adopt from an animal shelter. It is for anyone thinking about
> adopting a pet, wherever they live.
>
> **Features (all required):**
> 1. **Search and filters.** At the top, a search box plus filters for:
>    State (dropdown of the states that have pets listed), Animal (All / Dog /
>    Cat), Age (All / Baby / Young / Adult / Senior), Size (All / Small /
>    Medium / Large), and a "Good with kids" checkbox. The search box matches
>    pet name, breed, city, and shelter name. Results update as the user
>    changes any filter, and a line shows how many pets match. Include a
>    "Clear filters" button.
> 2. **Pet cards.** Show matching pets as a responsive grid of cards. Each card
>    shows the pet's name, animal type, breed, age group, sex, size, the
>    shelter's city and state, and a short personality line. Use a simple
>    illustrated placeholder (inline SVG or a colored initial) instead of
>    photos, since there is no internet access.
> 3. **Pet details.** Clicking a card opens an in-page details panel (not a
>    browser dialog) with the full description, whether the pet is good with
>    kids / dogs / cats, vaccinated and spayed/neutered status, the adoption
>    fee, and the shelter's name, address, phone, and email shown as text.
>    Include a "Close" button and close on the Escape key.
> 4. **Favorites.** A heart button on every card and in the details panel
>    toggles the pet as a favorite. A "Favorites" tab shows only saved pets
>    with a count in the tab label. Favorites are saved in `localStorage` so
>    they survive a page refresh; wrap storage access in try/catch.
> 5. **Sort.** A sort control with: Newest listed, Name A–Z, Lowest fee.
> 6. **Sample data.** Include at least 24 realistic adoptable pets (mix of dogs
>    and cats, ages, sizes) from at least 12 shelters in at least 12 different
>    states across the country, with realistic shelter names, cities, and
>    contact details that are clearly fictional.
> 7. **Stats.** Show three numbers above the results: total pets available,
>    number of shelters, number of states covered.
>
> **Technical rules:**
> - Deliver **one single HTML file** with all CSS and JavaScript inline.
> - No frameworks, no build step, no backend, no accounts, no external API calls.
> - Must work in a modern browser on both a phone (about 400px wide) and a laptop.
> - Use semantic HTML, give every form control a label, and make cards and
>   buttons keyboard-accessible.
> - Respect `prefers-reduced-motion`.
>
> **Design:**
> - Clean, friendly, uncluttered. One accent color, readable type, generous
>   spacing. Dogs and cats should be easy to tell apart at a glance.
> - Support both light mode and dark mode, following the system setting.
> - No horizontal scrolling at any width.
>
> **Testing checklist (include this at the bottom of your answer so I can verify
> the app):**
> - [ ] The app opens with all sample pets shown and correct stats.
> - [ ] Choosing a state shows only pets from shelters in that state.
> - [ ] Animal, Age, Size, and Good-with-kids filters narrow the results and the match count updates.
> - [ ] Typing in the search box filters by name, breed, city, or shelter.
> - [ ] "Clear filters" shows all pets again.
> - [ ] Clicking a card opens the details panel with shelter contact info; Close and Escape both close it.
> - [ ] The heart button adds a pet to Favorites and the tab count increases.
> - [ ] Favorites survive a page refresh.
> - [ ] Sorting by Name and by Lowest fee reorders the cards correctly.
> - [ ] The layout works at phone width with no horizontal scrolling.
>
> Output the full HTML file in one code block, followed by the testing checklist.

---

## Result

Claude built the app from Prompt 2 as a single HTML file: `shelter-match.html`
(in this same folder). It was published as a shareable link and tested against
every item in the checklist above. See TEST-RESULTS.md for the test log.
