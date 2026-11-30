# Tilt! — the forehead guessing game

A phone-on-your-forehead party game (like Heads Up), with 35 decks and 2,000+ words:
Bollywood, Indian stars, cricket, Indian food, Indian TV, Hollywood, TV series, anime, cartoons,
superheroes, music, celebrities, video games, sports, art, books, myths, countries, cities,
landmarks, world food, animals, science, inventions, tech, finance & economics, world history,
charades, professions, everyday objects… plus your own custom decks.

No build step, no libraries — just three files.

## Put it on GitHub Pages
1. Create a new public repo on GitHub (e.g. `tilt`).
2. Upload `index.html`, `decks.js` and this `README.md` (Add file → Upload files → Commit).
3. Go to **Settings → Pages → Build and deployment → Source: Deploy from a branch**,
   pick `main` and `/ (root)`, then **Save**.
4. After a minute your game is live at `https://<your-username>.github.io/tilt/`.
5. On your phone, open the link and use **Add to Home Screen** so it opens full-screen like an app.

## How to play
- Pick a deck (or **Mix decks** to combine several) and a timer.
- Hold the phone sideways on your forehead, screen facing your friends.
- **Tilt down = correct, tilt up = pass.** Or tap the right / left half of the screen.
- Keyboard (laptop): → / ↓ correct, ← / ↑ pass, Space pause.
- Scores go into the Hall of Fame on that device.

iPhone: tap **Allow** when Safari asks for motion access. Tilt needs https, which GitHub Pages gives you.

## Add your own words
- **In the app:** tap **＋ Make a deck**. Your decks are saved on your phone, and **🔗 Share**
  makes a link that adds the deck to a friend's phone when they open it.
- **For everyone:** edit `decks.js`. Each deck is one object; words are separated by `|`.
