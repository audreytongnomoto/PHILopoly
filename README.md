# PHILopoly

A Monopoly-style board game about the philosophy of science, made for PHIL 1800 at the University of Pennsylvania. Each player is a scientist building a research career. One lap of the board walks through the semester's readings, from Bright & Heesen to Bokulich.

**Play it:** open `index.html` in any browser, or visit the GitHub Pages link once it's set up (see below).

## What's in the demo

- **Play:** 2–6 players, any mix of humans (taking turns on one screen) and bots. Every space, deed, Peer Review card, Funding card and character power from the rulebook is included.
- **Simulate:** bots play hundreds of full games so you can see how the rules shape outcomes: win rate by character, game length, how often theories get falsified, and how often Public Trust collapses.
- **Compare:** runs the same number of games with Popper testing on and off, side by side.
- **Rules:** a one-page summary of how to play.

Tip for a quick demo: turn on **Tenure Review after 15 rounds** so a game ends in about 20 minutes.

## Rules in brief

- Roll two dice and move. Passing Grant Cycle pays $200. Doubles roll again; three doubles in a row means p-hacking, so go to Retracted.
- Buy unowned theories, Methods and Facilities, or they go to auction. Landing on someone else's pays them citations (rent).
- **Popper test:** before paying rent on a theory, pay the owner $50 and roll one die. On a 1 the theory is falsified and goes back to the bank, and you pay nothing.
- Own a whole color group to add Evidence; four Evidence become Consensus.
- Peer Review and Funding cards come from the readings (Popper, Longino, Harding, Parke & Hikuroa, Bright & Heesen, Cartwright, Schipani and more).
- The last scientist with grant money wins.

**Optional variants:** Tenure Review (highest net worth after a set number of rounds wins) and Public Trust (a shared track; if it hits 0, everyone loses).

**Differences from the physical game:** there's no trading between human players, and when you can't pay, the game sells Evidence and shelves theories for you automatically. Bots do make one kind of trade: they buy the last theory they need to complete a color group from another bot.

## Put it on GitHub Pages

1. Create a new repository on GitHub, for example `philopoly`.
2. Upload `index.html` and this `README.md` (Add file → Upload files → Commit).
3. Go to **Settings → Pages**. Under *Build and deployment*, choose **Deploy from a branch**, pick `main` and `/ (root)`, and save.
4. After a minute the game is live at `https://<your-username>.github.io/philopoly/`.

Everything is in a single HTML file with no build step and no dependencies apart from Google Fonts.

## Credits

Created by Audrey Tong-Nomoto, Arielle Willis, Riya Korde, and Nathan Wang for PHIL 1800.
