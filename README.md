# BeatSync

Web Programming rhythm game built with HTML, CSS, JavaScript, Vite and Firebase.

## Source map

- `index.html`: HTML entry; `src/main.js`: application entry.
- `src/ui/` and `src/styles.css`: screens, navigation and styling.
- `src/game/`: audio clock, gameplay, charts, song catalog and local audio cache.
- `src/settings/`: local settings fallback; `src/firebase/`: authentication and Firestore services.
- `public/assets/`: team design assets; `public/beatmaps/`: fixed charts.
- `scripts/`: chart import/provenance, emulator setup and production helpers.
- `tests/`: game, import, Firebase Emulator and browser checks.
- `docs/`: implementation and historical validation records. Older reports describe their original milestones, not current acceptance status.

## Run locally

Use Node.js 22 and Java 21 for the Firebase Emulator. Run `npm ci`, copy `.env.example` to `.env.local`, then run `npm run emulators` and `npm run dev` in separate terminals. Run `node scripts/seed-emulator-catalog.mjs` to create missing demo song metadata. Emulator credentials/data are separate from production.

## Build and checks

`npm run build` builds Vite into ignored `dist/`. Production requires your Firebase web configuration in ignored `.env.production` and `VITE_USE_EMULATORS=false`. See `src/firebase/client.js` for configuration validation. `npm test` checks gameplay; `npm run test:all` uses Emulators for integration checks. Never run write tests against production.

## Audio and retained charts

Neon Pulse is an original synthesized demo. Other songs use user-selected audio stored only in browser IndexedDB; do not commit or publish recordings without permission. Keep the currently hosted authorized audio when deploying a source-only build.

Historical Monitoring maps and Rabbit Hole's x0.9 map are retained for import provenance and referenced scripts/documentation. The active catalog in `src/game/song-catalog.js` determines selectable charts; Rabbit Hole Hard uses the original x1.0 chart stored as `rabbit-hole-lunatic.json`. All active imported holds are single taps at their original head timestamps.

Firestore is the only application database. User settings are UID-scoped; scores retain their original IDs and social data. Leaderboards select each UID's highest score per song/difficulty and use competition ranking for ties. Client score validation is not a server-authoritative anti-cheat system.
