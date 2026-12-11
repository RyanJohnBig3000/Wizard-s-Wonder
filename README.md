# Wizard’s Wonder

A Pathfinder 2nd Edition spell tracker for prepared casters. Build virtual spell lists instead of erasing and rewriting a paper character sheet, and see each spell’s practical effects without the flavor text.

## Publish on GitHub Pages
1. Put these files at the root of your repo (`index.html`, `styles.css`, `app.js`, `.nojekyll`, `README.md`).
2. In the repo, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select the `main` branch and the `/ (root)` folder, then save.
4. After a minute or two, the site is live at `https://<your-username>.github.io/<repo-name>/`.

You can also run it locally by opening `index.html` in a modern browser. No build step or server is needed.

## Features
- Create, rename and delete spell lists. Delete buttons are on the home page, and a warning appears if you name a list the same as an existing one.
- Search 70 spells by name, and filter by rank (Cantrip to Rank 10), tradition and rarity.
- Spell detail pages show only the fields a spell has (range, area, targets, defense, damage, heightened effect, duration), the full effect text, and a rarity tag for Uncommon and Rare spells.
- Spells with saving throws list their results (Critical Success, Success, Failure, Critical Failure) stacked for quick scanning.
- Add a spell at its normal rank or heighten it to any higher rank, up to Rank 10. Cantrips have no prepared count. Heightened damage updates on a list card for simple extra-dice spells.
- Track how many copies of a spell are prepared by typing a number or using the arrows.
- Filter a list by prepared rank.
- Spell-removal confirmation, controlled from the Profile page or the “Don’t ask again” switch (the two are linked).
- Profile icons: pick one of the built-in icons or upload your own pictures, confirm your choice, and delete icons you don’t want.
<<<<<<< HEAD
- Demo accounts (any username and password logs in), password screens, drop-down menu, and a Dark Mode switch on the Profile page.
- Delete a list with the trash can button on its page, and reset the search filters with Clear Filters.
=======
- Demo accounts, password screens, drop-down menu, light and dark mode.
>>>>>>> 46e852fb401a16952cca560424c8af20f63ec974

## Notes
- Lists, settings, uploaded pictures and demo accounts are saved in the browser’s local storage on the device where they were made.
- Accounts are a front-end demo only: no backend, real login, email or sync. Don’t use a real password.
- Spell text comes from the Pathfinder 2e data on Archives of Nethys (https://2e.aonprd.com) and the Foundry PF2e data files. The library is a sample, not a complete rules database, so check details against the official rules.
<<<<<<< HEAD
- Microsoft Clarity analytics (project zqmefgtobr) is loaded from `index.html`. Remove that script tag if you do not want visits recorded.
=======
>>>>>>> 46e852fb401a16952cca560424c8af20f63ec974
- Unofficial fan project, not affiliated with Paizo.
