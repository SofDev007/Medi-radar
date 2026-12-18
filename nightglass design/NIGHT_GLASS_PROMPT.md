# Task: Implement the "Night Glass" design across MediRadar (City Bus Tracker)

You are working in the `devanshkorde/Capstone` monorepo: `backend/`, `admin-panel/` (React 18 + Vite + Tailwind + MapLibre + `motion`), `passenger-app/` and `driver-app/` (Expo SDK 58 + Expo Router; maps are MapLibre GL JS inside Expo DOM components marked `'use dom'`), and `shared/` (design tokens, i18n, native UI kit).

Restyle the three frontends into **Night Glass**: a dark control-room look with frosted-glass panels floating over a dark map, neon route lines, glowing bus markers that leave light trails, and motion that explains state changes. This is a **frontend-only** change. Backend behaviour, REST routes, Socket.IO event names/payloads, auth, and data models must not change.

## 0. Reference material (read first)

- `design/night-glass/night-glass-reference.html`: a working animated mockup of all three apps. Open it in a browser (it loops 14 s) and read its CSS/JS for exact colours, radii, blur, shadows, easings and timings. Copy values from it; don't invent new ones.
- `design/night-glass/night-glass-reference.mp4`: the same mockup as a video.
- `DESIGN.md` ("Ticket Stock"), `PRODUCT.md`, `README.md`, each app's `AGENTS.md`, `shared/theme/tokens.js`, `shared/native/ui.js`, `shared/native/theme.js`, `shared/mapConfig.js`, `admin-panel/tailwind.config.js`, `admin-panel/src/index.css`, `passenger-app/src/components/PassengerMap.js`, `driver-app/src/components/RouteMap.js`.

Before writing code: read all of the above, then post a short plan (files you will touch, per phase) and continue without waiting.

## 1. Non-negotiables

1. **No behaviour regressions.** Every existing flow must still work: live tracking, ETAs, journey planner, driver applications, route/stop editor, alerts with sound + desktop notifications, location-off warnings, off-route/signal-lost flags, hold-to-send SOS for driver and passenger, Call 112, the 15-minute trail. Restyle and add motion only.
2. **i18n stays intact.** All 11 languages keep working. Never hard-code English strings; add new keys to `shared/i18n/locales/en.json` and copy the English text into the other locales as placeholders. Keep the Anek font family (it covers the Indic scripts) for all body and UI text. Space Grotesk and JetBrains Mono may be used **only** for Latin-only numerals, codes and tracked labels (bus numbers, plates, timestamps, KPIs).
3. **Red is reserved for emergencies.** Alert red `#FF4D6D` is used only for SOS, panic and critical flags.
4. **Contrast.** Text on glass must meet WCAG AA (4.5:1 body, 3:1 large). Glass panels over a busy map need enough tint (or a scrim) to pass this. Verify it.
5. **Reduced motion.** Respect `prefers-reduced-motion` on the web and `useReducedMotion()` from Reanimated on native: no looping flows, pulses or particles; state changes become simple fades.
6. **Low-end Android performance.** Target: 60 fps on mid-range phones and no jank on a 3–4 GB RAM device. Blur is the expensive part, so use the fallback strategy in §3.
7. **Driver safety.** On the driver screen, no decorative looping animation sits in the driver's eye line. Only the progress ring, the arrival confirmation and alerts animate. Tap targets ≥ 56 px.
8. **Theme strategy.**
   - Night Glass becomes the **dark theme** of the whole product.
   - Admin panel: Night Glass by default.
   - Driver app: Night Glass replaces the current "night stock" and is the default.
   - Passenger app: follows the system setting (`userInterfaceStyle: 'automatic'`), with a Light / Dark / System choice in Settings. Light stays "Ticket Stock" because passengers use the app in direct sunlight.
   - Put a single `THEME_DEFAULTS` object in `shared/theme/tokens.js` so this policy can be changed in one place.
9. Work on a new branch `feat/night-glass` and commit after each phase with a clear message. Don't push.

## 2. Phase 1: tokens and design docs

In `shared/theme/tokens.js`, add a `glass` token set alongside the existing tokens. Don't delete Ticket Stock.

```
bg.deep #04060C · bg.map #0A0F1C · bg.raised #0E1424
glass.fill rgba(22,30,52,.55) · glass.fillSolid rgba(22,30,52,.88) (no-blur fallback)
glass.border rgba(255,255,255,.13) · glass.highlight inset 0 1px 0 rgba(255,255,255,.08)
glass.shadow 0 20px 40px -18px rgba(0,0,0,.7) · glass.blur 18px · glass.saturate 150%
radius: panel 18 · pill 999 · card 16 · chip 12
text: primary #EAF0FF · secondary #9AA6C7 · muted #8B97B8
neon: cyan #3EE6FF · violet #8B7CFF · lime #B6FF5C · pink #FF6BD6 · alert #FF4D6D
gradient.accent linear(135deg, cyan → violet) · gradient.progress linear(90deg, violet → cyan) · gradient.ring violet → lime
aurora blobs: #2B3BFF, #7A2BFF, #0FB5C9 (blur 90px, opacity .35–.55, slow 14 s drift)
motion: easeOut [0.16,1,0.3,1] · spring {damping 14, stiffness 180} · fast 180 · base 280 · slow 420 · markerGlide 1000
```

- Add `neonForRoute(route)`, which maps each route's stock (mint/buff/sky/rose/lilac) to a neon colour, the same way `stockForColor` works now. Routes must keep a stable colour.
- Add a status mapping: live → lime, delayed → `#FFC857`, off-route/signal-lost → pink, emergency → alert.
- Add a "Night Glass" section to `DESIGN.md` covering principles, tokens, components and the do/don't rules above.

## 3. Phase 2: shared glass primitives

**Web (admin panel + Expo web)**
- Tailwind theme extension for the glass tokens.
- A `.glass` component class: `backdrop-filter: blur(18px) saturate(150%)`, fill, border and highlight.
- `@supports not (backdrop-filter: blur(1px))` falls back to `glass.fillSolid`.

**Native**
- Create `shared/native/Glass.js`: a `<Glass>` component built on `expo-blur`, installed with `npx expo install expo-blur` in both apps. Follow the **SDK 58** docs:
  - On Android, wrap the blurred content in a `BlurTargetView` and pass `blurTarget` plus `blurMethod="dimezisBlurViewSdk31Plus"`. Real blur on Android 12+; older devices fall back.
  - Fall back to `glass.fillSolid` with no blur when any of these is true: Android API < 31, the user turns on "Reduce effects" in Settings (new toggle, persisted in AsyncStorage), or blur over the map webview renders incorrectly.
  - **Test blur over the Expo DOM map.** If it doesn't work, use the solid fallback over the map and real blur elsewhere. Document what you found.
- Add `react-native-reanimated` (plus `react-native-worklets` if SDK 58 requires it) with `npx expo install`, and configure Babel exactly as the current Expo docs say. Use `react-native-svg` (already installed) together with Reanimated `animatedProps` for rings and sparklines. Don't add Skia unless something truly needs it.
- Restyle the existing `shared/native/ui.js` components (Ticket, Stamp, RouteBadge, StageStrip, Button, Field, Banner, Sheet, PanicButton, PanicSheet) so they render in Night Glass when the theme is dark. Keep their props and APIs unchanged so screens don't break.

## 4. Phase 3: dark neon map (all apps)

Use the free, keyless **OpenFreeMap "dark"** style: `https://tiles.openfreemap.org/styles/dark` (a Dark Matter fork).
- Add `MAP_STYLE_DARK_URL` to `shared/mapConfig.js`.
- Add `applyNightGlassStyle(map)`, which recolours it after load with `setPaintProperty`: background `#0A0F1C`, roads `#131A2C`/`#10172A`, water a deep navy, muted labels.
- Remove the CSS `invert()` filter hack from `driver-app/src/components/RouteMap.js` and use the dark style instead.
- Use Maputnik only if a full style fork turns out to be cleaner.

Route lines (MapLibre layers, shared helper in `shared/`):
- A glow layer: same geometry, `line-width` ~8, `line-blur` ~6, opacity .75.
- A core layer: width 3.5, the neon colour.
- A "flow" layer: white, `line-dasharray` animated by stepping through a dash sequence with `requestAnimationFrame` (the MapLibre "animate a line" pattern). Disabled under reduced motion and when the tab is hidden.

Bus markers (HTML markers or a symbol layer, whichever the current code uses):
- A neon dot with a white core and a pulsing ring.
- A **light trail**: a `line-gradient` layer (source needs `lineMetrics: true`) built from a client-side ring buffer of the bus's last ~12 GPS points, transparent → route colour.
- Keep the existing 1000 ms marker glide.

Floating **ETA chips** anchored above buses (glass pill `12 · 4 min` with a pointer). Shown on the passenger map for buses relevant to the selected stop/journey, and on the admin map at zoom ≥ 14. They must not overlap; hide lower-priority chips when they collide.

## 5. Phase 4: admin panel

Use `motion/react` (already installed), Tailwind and `lucide-react`.

- **Shell (`Layout.jsx`):**
  - Dark `#04060C` background with the slow aurora blobs.
  - Replace the sidebar with a floating vertical glass **icon dock** (labels as tooltips). The active-item highlight is a gradient pill that slides between items using a shared `layoutId`.
  - The Alerts badge pulses when unread.
- **Live map (`LiveMap.jsx`):**
  - Full-bleed dark map. All UI floats in glass panels.
  - Top-left: KPI glass cards (Buses live, On-time %, Avg delay) with count-up numbers and sparklines that draw in. Compute them from the data the page already has; no new endpoints.
  - Right: the **Live feed** panel, built from existing socket events (stop reached, trip started/ended, back on route, signal restored, delays, SOS). New items slide in from the right, older ones shift down, max ~6 visible, and SOS items get a pulsing red border.
  - Bottom: a **replay scrubber** with event ticks for the last 15 minutes. It uses the existing location-history/trail data. If no endpoint supports this, show live-only and leave a TODO; don't invent APIs.
  - Selecting a bus opens the existing timetable/stage-strip detail inside a glass panel.
- **SOS choreography** (when a panic alert arrives through the existing realtime flow):
  1. A red glass toast springs in.
  2. The map `flyTo`s the bus (zoom +1.5, ~1.2 s, ease-out).
  3. Red ripple rings expand from the bus.
  4. A **radial action menu** fans out around the marker: Call driver, Call 112, Trail. These are wired to the existing handlers.
  - Keep the existing sound and desktop notification. Dismissing returns the camera to where it was.
- **Other pages:** Dashboard, Alerts, Bus/Driver management, Driver applications, Route editor, Analytics, Login.
  - Glass cards and dark tables (row hover glow, sticky glass header).
  - Radix dialogs/selects in glass.
  - Recharts with a dark theme and neon series.
  - `sonner` toasts in glass.
  - Login: centred glass card over the aurora.

## 6. Phase 5: passenger app (dark theme)

- **Live arrival pill:** an island-style black pill at the top. When the user is tracking a bus, it springs open into a live card (route badge, "Arriving at <stop>", big minutes, gradient progress bar). It collapses into a compact `● 12 · 2 min` pill when the user scrolls or opens the sheet.
  - Optional, only if it's simple: mirror it as an ongoing Android notification via `expo-notifications`.
  - Don't attempt iOS Live Activities in this task. Leave a note instead.
- **Map:** the neon map from Phase 3 with the user dot (pulsing), ETA chips and route flow.
- **Floating controls:** glass search pill at the top; a right-side stack of glass FABs (locate, layers, SOS). The SOS FAB reuses the existing PanicButton logic unchanged.
- **Journey options:** a horizontal snapping carousel of glass cards using `FlatList` with `snapToInterval`. Each card shows route badge, destination, big minutes, status/fare/transfer meta. The focused card is scale 1, opacity 1; neighbours are scale .92, opacity .55 (Reanimated scroll interpolation).
- **Bottom sheet (`BottomSheet.js`):** glass surface, same snap behaviour.
- **Settings:** add the Light/Dark/System theme choice and "Reduce effects".

## 7. Phase 6: driver app (Night Glass HUD)

`home.js` and its components:
- **Top glass pill:** route badge, "Trip n of m", live GPS indicator (the existing location-on/off state; red when off).
- **Progress ring** (220 px, SVG + Reanimated):
  - Fills violet→lime as the distance to the next stop shrinks, driven by the existing tracking data.
  - The centre shows the distance (m/km) and "to <next stop>".
  - On arrival it completes, an 18-particle burst plays once, and the centre morphs to "Arrived ✓". Then the next stop slides in and the ring resets.
- **Glass chips row:** Speed (from location updates, if available), Status (on time / delayed, from existing delay data), Stop n/14.
- **Turn card:** only if routing already provides manoeuvres (ORS). Otherwise omit it; don't fake it.
- **Bottom row:**
  - Restyle the existing SlideToConfirm with a glass track and gradient fill, keeping its logic.
  - Glass "Report" button.
  - "Hold · SOS" button using the existing panic hold logic.
- Location-off warnings and the 15 s → depot escalation still show prominently. Use the alert colour with a glass banner.
- Apply the same theme to the login, register, application and settings screens.

## 8. Phase 7: verification (required before you finish)

1. Backend: `cd backend && npm install && npm test` must pass unchanged. Then run `npm run demo`, which gives an in-memory DB and 4 simulated buses.
2. Admin: `npm run build` passes, and `npm run dev` works against the demo backend. Log in with `admin@demo.local` / `Demo@1234`.
3. Apps: `npx expo start --web` for both. Driver demo login: `demo.driver1@transit.local` / `Demo@1234`. `npx expo-doctor` is clean for the new dependencies.
4. With Playwright (install it if needed), take screenshots of:
   - the admin live map at 1440×900, with and without an SOS
   - the passenger home at 390×844, in dark and light
   - the driver home at 390×844, before arrival and during arrival
   
   Save them to `design/night-glass/screens/` and compare them against the reference HTML. Fix visible differences.
5. Trigger an SOS from the passenger web app and confirm the admin choreography runs and the sound/notification still fire.
6. Check contrast of the main text/glass pairs and list the ratios.
7. Turn on reduced motion (the OS setting, or Chrome DevTools → Rendering → emulate) and confirm that loops stop.
8. Switch languages to Hindi and Tamil and confirm nothing overflows or breaks.

## 9. Final report

Finish with a short summary:
- what changed, per app
- new dependencies
- screenshots folder
- the blur-over-map finding
- anything skipped or left as a TODO, and why
- how to switch the theme policy in `THEME_DEFAULTS`
