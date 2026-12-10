# Tchoukball Manager (HKUST ver.)

A browser-based management game for the HKUST Men's Tchoukball squad. The game runs as a static website and stores career progress locally in the browser.

## Play

- Open the published GitHub Pages address, or open `index.html` in a modern desktop browser.
- No installation, build step, server, database, or account is required.
- Use the left navigation to manage the squad, set the Team Sheet, train players, scout opponents, follow the league and play matches.

## Competition

The career runs for three seasons. Each season uses a five-team single round-robin league. A win earns 3 points and a draw earns 1 point; points are followed by goal difference as the league tiebreaker. The top four teams enter the semi-finals (1st vs 4th and 2nd vs 3rd), followed by a final and a bronze-medal match. Knockout matches consist of three 15-minute periods; if level, repeated three-minute extra-time periods are played until there is a winner.

## Squad and match management

- The HKUST squad contains 15 players: 7 starters, 5 substitutes and 3 reserves. Matchday substitutions are unlimited.
- Player records include Shooting (SHO), Passing, Defending, Tactical Awareness, Stamina, OVR, Potential, fitness, form, preferred positions and preferred roles.
- Squad numbers and player roles can be adjusted in the game. On the Team Sheet, tap one player and then another to exchange court positions or squad groups; desktop drag-and-drop is also supported. Internal player IDs are maintained by the game and are not shown in the interface.
- Team Sheet settings are restored after each match; match fitness, development and match statistics carry forward.
- Match Centre includes Quick Sim and a controllable Match Deep Dive. Match simulation uses three alternating attacking possessions per minute, with both teams receiving an even share over time. Opponent teams use rotating 12-player squads.
- Player development, form, season records and a three-season career summary are retained.

## Saving and privacy

Career summaries count the HKUST league and knockout matches; a championship is recorded only when HKUST wins the final. Career data is saved in the browser's `localStorage` on the device and browser where the game is played. It is not automatically synchronised between devices or browsers and is not uploaded to a game server. Clearing browser site data will remove the local save. The **Reset career** control permanently clears the current local career after confirmation. Use **Play Again** after completing a career to begin a new one.

## Publishing with GitHub Pages

1. Create a public GitHub repository.
2. Upload the contents of this folder to the repository's root. `index.html`, `app.js`, `data.js` and `styles.css` must be at the root level, not inside an extra nested folder.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/(root)`, then save.
5. Open the Pages URL shown by GitHub after deployment completes.

## Project files

- `index.html` — application entry point and navigation shell.
- `app.js` — game interface, career state, match simulation and progression.
- `data.js` — HKUST roster, opponent clubs and competition fixtures.
- `styles.css` — responsive interface styling.

## Notes

This is a client-side, single-player game. It does not provide online multiplayer, cloud saves, user accounts, transfers or a live connection to external league data. Google Fonts are requested from Google when internet access is available; the game logic and assets are otherwise included in this folder.


## v35 mobile Team Sheet interaction fix

- Uses touch pointer events for deliberate taps on court slots and squad cards, with movement tolerance to avoid triggering swaps while scrolling.
- Prevents duplicate handling of the synthetic click after a touch.
- Keeps desktop drag-and-drop behavior and the same lineup/squad swap rules.


## v36 mobile Team Sheet interaction fix
Player selection now uses the browser's native click activation on touch devices. The previous custom pointerdown/pointerup handler has been removed to avoid suppressing the synthesized click on some mobile browsers. Desktop drag-and-drop remains available.


## Final navigation update
- Match Centre is now the default landing page and the first navigation item.
- The former Dashboard overview has been consolidated into Match Centre with the next fixture, squad overview, management shortcuts, league position and recent result.
- Reset Career is displayed in the top bar so it remains visible on narrow mobile portrait screens. The existing confirmation prompt and save-reset behaviour are unchanged.
