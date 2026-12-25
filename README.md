# Kernal Konnect 4 🍿🍬


**v1.2.3:** 📧 Support & Suggest forms also send a backup copy to the PopMash backup folder.
**v1.2.2:** 🔊 **Narrator learns How to Play + Rules** — tapping Narrate on the welcome now speaks How to Play, Rules and Good to Know in full (not just the slide on screen); flipping slides no longer stops it, a stuck/silent utterance is skipped after ~8s so narration keeps going, and poor network voices fall back to the device default voice.

**v1.2.1:** 🩹 **Freeze fix** — the 🔊 Sound toggle repainted its label on every page change, which retriggered itself forever and could freeze the game blank on open. It now only touches the page when the label actually changes.

**v1.2.0:** 🔊 Sound On/Off master toggle on the home screen — controls music + sound effects together, remembered, gentler volume. Narrate fixed for Android phones: tap 🔊 Narrate in How to Play / Rules to hear them read aloud (works even if Sound is OFF).
**v1.1.8:** ❤️ Donate button at the bottom — popmashgames@gmail.com, with a thank-you message: it helps keep these games free and supports local families in the developer's area.
**v1.1.7:** 💬 Support & Feedback + 💡 Suggest a Game popups fixed — real buttons (not mail links), direct tap handling, centred form that always shows; Send auto-emails popmashgames@gmail.com with thank-you.
**v1.1.5:** 💬 Support & Feedback + 💡 Suggest a Game popups with fill-out fields; Send automatically emails popmashgames@gmail.com and shows a thank-you message (email/copy fallback if auto-send fails).

Four in a row, PopMash style: popcorn vs candy on a glowing 7×6 board.
Free browser game — no download, no sign-up. A PopMash game.

**Play:** https://kernalkonnect4.pages.dev/ (target link; see Hosting below)

## Modes
- **🤖 Vs Computer** — Easy (casual mistakes), Medium (takes wins, blocks
  threats, depth-3 search), Hard (alpha-beta minimax, depth 7 + positional
  scoring; always takes immediate wins and blocks single immediate threats).
- **👥 Pass & Play** — two players, one phone.
- **🌐 Play a Friend** — create a room, share the invite link or 6-character
  code. Your friend picks their own name and joins. Host-authoritative over
  multi-relay MQTT (broker.emqx.io, broker-cn.emqx.io, test.mosquitto.org —
  all connected at once, publish on every relay, dedupe by message id / state
  sequence). Refresh mid-game keeps you in the game; rooms rejoin for 7 days;
  opponent-away notice offers Wait or Computer-fills-in (friend can rejoin and
  reclaim their seat).

- **🚪 Exit to Main Menu** — in-flow button under the board (and in the ☰ Menu)
  returns to the home/main menu; the saved game stays resumable from home.

## Rules
Drop a disc into a column; it falls to the lowest empty spot. First to four
in a row — horizontal, vertical, or diagonal — wins the round. Full board
with no four is a draw. Scores tally across rounds; first player alternates
every round; rematch button after each round.

## Files
- `index.html` — the whole game (single file, engine + UI + online rooms)
- `manifest.json`, `sw.js` (cache `kernalkonnect4-v1.1.5`, network-first
  navigation so refresh loads the newest version)
- `icon.svg` / `og-card.svg` — SVG wrappers embedding the PNG art as data
  URIs, so a text-only GitHub snapshot push carries the artwork
- `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`, `og-card.png`
  (1200×630) — binary originals. **PWA icon limit, honestly:** the GitHub
  snapshot push is UTF-8 only and cannot carry these PNGs. The manifest lists
  the SVG icon first plus the PNGs; on a GitHub-only deploy the PNG entries
  404 (some browsers then refuse install / iOS home-screen icon falls back),
  and `og:image` (og-card.png) won't render in link previews until the PNGs
  are uploaded (e.g. Cloudflare Pages direct upload of this folder, or
  GitHub web upload). Everything else works from the text files alone.
- `test-engine.js` — headless tests: `node test-engine.js` (33 checks:
  win detection all directions + edges/corners, draw, illegal/full column,
  AI takes win / blocks horizontal+vertical+diagonal, 6 scripted trap lines
  vs Hard, AI-vs-AI complete games, Hard latency)

## Version
v1.1.7 — footer stamp in `index.html` (`APP_VERSION`), `sw.js` cache name
must match on every update; bump the patch each release.

## Hosting (target)
GitHub repo `gregorykarras7-sudo/kernal-konnect-4` + Cloudflare Pages project
`kernalkonnect4` (production branch `main`, no build command, output `/`),
giving https://kernalkonnect4.pages.dev/. Invite/share links use that clean
domain only — never a personal name or GitHub username.

Analytics: invisible GoatCounter (`cribclash.goatcounter.com`) with
`?src=` first-touch tagging (`/src/kernalkonnect4/<src>`), same pattern as the
other PopMash games.

**v1.1.9:** 🔊 Narrate button in How to Play / Rules (and the welcome slides) — tap to hear the rules read aloud, tap again to stop.

**v1.2.4:** 🏆 After you win, the game asks if you want to save your score to the leaderboard — tap Yes, fill in your username (prefilled if you've saved before), and your score shows up on the board. No thanks = nothing is published.
