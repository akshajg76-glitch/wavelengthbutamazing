Wavelength Party Board

Files:
- index.html: page structure
- style.css: visual design and responsive layout
- script.js: game logic and the 100 category pairs

Run locally:
1. Keep all three files in the same folder.
2. Double-click index.html to open it in a browser.

Publish with GitHub Pages:
1. Create a GitHub repository.
2. Upload these three files to the repository root.
3. Open Settings -> Pages.
4. Under Build and deployment, choose Deploy from a branch.
5. Choose the main branch and /(root), then Save.

Game notes:
- This is a shared-device party board; it does not need accounts, rooms, or a backend.
- The target is hidden during the guessing phase.
- The blue centre stays fully inside the semicircle; outer scoring bands are clipped at the edges.
- Team scores persist between rounds. Use the reset icon to clear them.


Version 2.0 additions:
- Click either team name in the scoreboard to edit it (up to 20 characters).
- Use the bottom-left and bottom-right arrows to cycle through seven colour palettes.
- The category spectrum card has red and green endpoint panels.
- The semicircle background stays white; only scoring sectors are coloured.
- End Match opens an in-page match summary with final scores and completed-round history.
- New Match clears scores and round history while keeping custom team names.
- A round is recorded only after Confirm & Reveal.
