# Design note: the marketplace portholes (owner-approval mock)

Date: 15 Dec 2026. Status: round portholes approved by the owner on 15 Dec; scenes redrawn after his feedback (revision 2, below). No app code written, nothing committed, no PR.
Plan parts read: E.3 (marketplace shell), U.1 to U.5 (One Sun, Seal, tiers, Rive rules), U.3 (marketplace row), V.7 (the portholes reused in "Build your place"), Y (benchmarks), X.2 phase 5.
Mock: `design-notes/mocks/marketplace-portholes.html` (one self-contained file, no network). Screenshots: `design-notes/mocks/marketplace-portholes-light.png` and `marketplace-portholes-dark.png`. URL options: `#dark`, `#tier=lite`, `#tier=still`.

## 1. What the mock shows

1. **Marketplace home** on a 360 dp phone: five 56 dp portholes (5 x 56 + 4 x 12 gaps + 2 x 16 margins = 360), labels under each, in the order Eat, Shop, Stay, Ride, Fuel. Two-tone: the upper tone carries the "Marketplace" pill (with the real three-tier mark), saved and squircle avatar, search and the portholes; the lower tone (account accent) carries the "Near you" cards. Doodles are on the upper tone only and fade out before the lower tone. The main navigation is hidden (full-screen portal, decided).
2. **Each porthole:** frosted glass tinted in the vertical's colour, a small living scene, a rim, a specular highlight that follows tilt on Full, a contact shadow (no glow). Scenes: Eat steam over a plate, Shop a product catching a glint on a shelf corner, Stay a lit window with a swaying curtain, Ride a coach headlight sweeping, Fuel a nozzle with a falling drop.
3. **Reorder (live, and captured):** hold 0.45 s lifts the porthole (scale 1.14, deeper shadow); the others wobble and slide aside; a tick counter stands in for the haptic at each slot; "Done" ends it. The mock persists the order in memory only; the real one saves it to the account.
4. **Dive-in frames:** five frames of a 520 ms transition (0, 130, 260 peak, 390, 520 ms) for any vertical (selector). The porthole grows to fill the screen, its scene cross-fades into the entrance, and the glass distortion peaks at 260 ms.
5. **Five entrances,** each its own world, with its own sheet, not a shared grid: Eat an empty dining room with the Restaurants/Dishes toggle and a "Book a table" card; Shop a shelf wall with Stores/Products and a three cut-out shelf strip; Stay a dusk facade with Hotels/Rooms and "from GH¢ — a night"; Ride a yard and departures board with Operators/Trips and next departure; Fuel a night forecourt with a price board, grade chips (no toggle) and "Pick your pump".
6. **Tiers:** Full, Lite, Still on the same row, switchable for the whole page.

Rules honoured: unknown values show a dash (rating, rooms free, seats left, prices), never 0; no cedi notes or coins; squircle (n = 5 superellipse) avatars; Hugeicons-style stroke icons (stand-ins drawn in the mock; the app uses the real package); no glow; shadows only where they help; no Real Estate; the logo is the real three paths of `AZM-frontend/assets/brand/azaman_mark.svg`, never rasterised; sample copy is labelled "Sample ...", no real business names. Light and dark both captured.

## 2. Benchmarks (plan part Y rule)

I compared from the plan's Y.1 research and from memory of the products. I have **not** saved side-by-side screenshots to `design-references/` yet (the guideline asks for that; open item below). Statements marked "from memory" were not re-verified today.

| Leading app | What it does | What we take / where we differ |
|---|---|---|
| **Apple iOS 26 Liquid Glass** (HIG, WWDC25; Y.1) | Glass only on floating controls, never on content; dimming where glass sits on bright content; never glass on glass | Portholes are floating chrome and the only glass on the screen. Labels sit on the upper tone, not on glass, so there is no readability layer to fail. Solid-tint fallback on Lite and Still |
| **Airbnb 2025 category icons** (Y.1) | Hand-animated 3D icons per category | Same direction, but ours are round windows with a living scene, so each category shows a world rather than an icon. We stay closer to its restraint: one moving element per scene |
| **Wolt 2026 redesign** (Y.1) | Product-led, "window shopping" discovery | Our entrances are product- and place-led, and the Places/Items toggle is per vertical |
| **Uber Eats and Grab (from memory)** | One horizontal row of category chips or icons on a shared grid of cards | Where we beat them: the choice is a world you enter; no shared grid; each vertical's cards are built for it |
| **Revolut and Monzo home reorder** (Y.1) | Users choose and reorder what is on Home | Same mechanic (hold, drag, saved to the account), shown here with a wobble and ticks |
| **Material 3 Expressive** (Y.1) | Spring motion, shapes that morph between states | The porthole morphs from circle to full screen; spring easing on the lift and slide. One element changes shape between states (checklist item 5) |

Benchmark checklist (Y.2) status for this screen: 1 partly (named apps above; saved screenshots owed), 2 yes, 3 yes, 4 not measurable until built (see section 4), 5 yes, 7 yes (one tap to a vertical), 11 stand-in only (real hero asset is the Blender diorama), 15 partly (56 x 84 hit area, labels; large-text and screen-reader behaviour are described in section 3, not proven).

## 3. Behaviour and accessibility to build

- **Tap:** dive. **Press and hold 450 ms:** reorder mode (the same hold time as list reordering elsewhere in the app; confirm). Dragging crosses a slot at the neighbour's centre and fires one light haptic tick. "Done" and a tap on empty space end it. Order is a server-saved preference per account.
- **Screen readers:** each porthole is a button, "Eat, 1 of 5", with custom actions "Move left" and "Move right" so reordering does not need a drag. The scene is decorative (`excludeSemantics`).
- **Large text:** the label wraps below the disc; the disc stays 56 dp.
- **Reduced motion:** forces Still. Scenes are static frames, no tilt, no wobble (a 2 degree tilt plus a dashed rim shows reorder mode instead), the dive is a 160 ms crossfade; dragging still works.
- **Back:** the "Marketplace" pill on the entrance reverses the dive, so the user can leave the way they came in.
- **Rings for statuses:** the plan puts story rings on store logos in the marketplace; they appear on store avatars inside the verticals, not on the portholes.

## 4. Implementation approach

Principle: the mock's visual story is built from three layers, with the cheapest one that works used first.

1. **Scene (inside the disc).** Blender renders a small diorama per vertical, lit by One Sun (albedo, normal and ambient-occlusion packed in one WebP, per plan U.1), at about 168 x 168 px (3x of 56 dp). Rive adds only the touch that moves (steam, curtain, headlight sweep, nozzle drop, glint), following the Rive conventions in U.5: one view model per file (`PortholeVM` with vertical, tint, `reducedMotion`), brand colours bound not baked, file under 150 KB, no embedded photos. A single `porthole.riv` with five artboards is the target, reusing one glass overlay.
2. **Glass.** `shaders/porthole.frag`: refraction (a small normal-map offset on the scene texture near the rim), rim, specular driven by `AzLight`, and a thin inner shadow. For the dive, the same shader takes a `uProgress` uniform. The mock's displacement is `feTurbulence` plus `feDisplacementMap`; the shader uses a low-frequency noise or a radial lens offset instead, with the amplitude `sin(pi * p)` so it peaks mid-way and is zero at both ends.
3. **Transition.** A hero-style overlay route: the porthole is captured to a texture, an expanding circular clip reveals the entrance, the porthole scene scales up and cross-fades into the entrance (what the mock shows), and the rim fades before landing. In Flutter this is a custom `PageRouteBuilder` with a `ClipPath` circle driven by one `AnimationController` (520 ms, a spring curve), the entrance already built behind it and paused until the route settles.
4. **Entrances.** Each vertical's entrance is its own screen (the existing vertical screens are extended, not replaced). The dive lands on its static hero, then its own motion starts (steam, curtain, forecourt lights) per its own tier rules.
5. **Reorder.** `ReorderableList`-style with a custom proxy decorator, wobble driven by a single shared ticker (one controller for all five), slide-aside via implicit animations, and a `HapticFeedback.selectionClick` at each slot. Order saved through the existing preferences endpoint (needs a backend field: see questions).
6. **Tiers.** `AzTier` decides, per plan U.4. Full: Rive scenes live, tilt light, dive with the shader. Lite: pre-lit still image plus the one signature Rive touch at a low frame rate, dive grows without distortion. Still: static frames, crossfade. Every effect lands in all three before its PR can merge, with a golden test per tier and a test that Still is chosen when `MediaQuery.disableAnimations` is true.
7. **Business onboarding reuse (plan V.7 step 2).** The same `PortholeRow` widget powers "What kind of place?" in the business portal (web: Rive web player plus a CSS or canvas fallback for the glass). One component, two surfaces.

## 5. Low-end Android performance notes

I have not measured anything: no build exists yet. These are budgets and decisions to make it measurable, to be checked on the reference low-end phone (the plan's 60 fps rule; which model is the reference is an open question below).

- **Idle cost is the real risk, not the dive.** Five continuously animating scenes on a screen that stays open is the worst case. Rules: pause every scene when the route is not on top, when the app is backgrounded, and while the list below scrolls fast; at most 2 scenes animate at once on Lite (round-robin, one signature touch each).
- **One ticker, one texture each.** Each scene is one pre-rasterised texture plus one small Rive overlay; no five `ShaderMask` or `BackdropFilter` layers. `BackdropFilter` blur is avoided entirely: the frosting is baked into the scene texture, so glass costs a rim and a highlight overlay, not a blur pass.
- **Shader budget.** `porthole.frag`: at most 8 texture samples and no loops; run only during the dive (about 520 ms) and for the tilt highlight on Full. A fixed-highlight, shader-free version ships for Lite.
- **Dive.** The screen-filling frame is the expensive one. Mitigations: raster-cache the entrance's static hero as one image for the transition, start the entrance's own animations only after the route settles, cap shader resolution at 0.75x during the peak distortion frames (the distortion hides the softness), drop to the Lite grow-only transition if two or more frames in the first 15 miss the 16.6 ms budget, then record the choice for the session.
- **Memory:** five 168 px WebP scenes plus Rive files under 150 KB each is under 2 MB; entrance hero images are loaded on tap and freed on exit.
- **Start-up:** the 2 s first-launch test render (plan U.4) also decides Full or Lite for the portholes.
- **Verification to run before merge:** Flutter DevTools frame times on the reference phone for idle home, reorder drag and dive (all three tiers), the Impeller shader-compile jank check (warm the shader at first frame behind the splash), and a battery sample for 5 minutes idle on the marketplace.

## 6. Decisions I need from you

1. **Vertical colours.** The mock proposes Eat `#E4572E`, Shop `#7B5CD6`, Stay `#0E9AA7`, Ride `#2F9E5B`, Fuel `#E0A100`. I found no existing per-vertical colour tokens in `AZM-frontend/lib/theme`. Approve, or give your own? (Eat and Fuel were the pair closest in hue, so Fuel is amber.)
2. **Round, not pills.** The plan lists this as a proposal. Does this mock settle it?
3. **Reorder hold time** 450 ms and the wobble amplitude (2.4 degrees). Fine, or calmer?
4. **Distortion strength** at the dive's peak (the mock uses about 20 px of displacement). Dramatic, or just a hint?
5. **Entrance feel.** Do you want the porthole scene to morph into the entrance (as the mock does, a cross-fade), or should the real Blender diorama simply be the first frame of the entrance, so the entrance is the same picture, larger? The second costs more Blender work (about 3 to 4 days in the plan covers the portholes; the larger first frames are extra).
6. **Order storage.** The marketplace order needs a small server preference (a list of five keys). Is it a field on the existing user preferences, or a new one? I would not add anything on the server until you approve the mock.
7. **Reference low-end phone.** Which model is it? Section 5's budgets need one.
8. **Benchmark screenshots.** Shall I capture the named apps' category rows into `design-references/` (you gave 21 images already; the apps above are not in them as far as I can see), or will you add them?
9. **Hugeicons.** The mock draws stand-in icons. Confirm the exact glyph names to use for back, search, heart and saved, which I will match when this goes into the app.
10. **Doodles.** The mock puts three tiny line doodles on the upper tone. Per the rule, they stay on the upper tone and fade out; do you want more or none on this screen?

## 7. Not done / limits

- The scenes are SVG stand-ins; the real Blender and Rive scenes and `porthole.frag` are not built. The mock's distortion is an SVG filter, so the look of the real shader will differ.
- Frame timing is eyeballed, not measured; there is no device test.
- The mock's reorder is real in a desktop browser (pointer events) but untested with touch.
- Screenshots were taken with headless Chrome at the Full tier; the animated state is one arbitrary frame.

## 8. Revision 2 (15 Dec 2026): owner feedback and engineering decisions

Owner: round portholes approved; he likes the mock and the dive-in; scenes must read instantly as their vertical. The mock's scenes are redrawn: Eat is a bowl of jollof rice with fried plantain, a tomato slice and steam on a table; Shop is a storefront with a striped scalloped awning, two shelves of goods and a glint on the glass; Stay is a hotel facade at dusk with warm windows (a bed in one, a swaying curtain in the other), an arched door, a hanging key tag and a moon; Ride is a tro-tro with a window row, roof luggage, turning wheels, a moving road and a headlight beam; Fuel is a forecourt with a lit canopy, a pump with a display (a dash for an unknown price), hose and nozzle and a falling drop. All scenes are drawn in a 56 unit box of rectangles, rounded rectangles, ellipses, circles and simple paths so the app can paint them with CustomPainter from the same numbers.

Decisions taken as senior engineer (answers to section 6):
1. Colours: Eat #E4572E, Shop #7B5CD6, Stay #0E9AA7, Ride #2F9E5B, Fuel #E0A100, kept.
2. Round: settled.
3. Hold time 450 ms (matches list reordering), wobble 2.4 degrees at a 260 ms period; Lite uses the same wobble, Still uses a fixed 2 degree tilt and dashed rim.
4. Distortion peak: a subtle lens offset of about 12 dp at 260 ms (a hint, not a swirl); Lite and Still have none.
5. Entrance: the porthole scene morphs (scales and cross-fades) into the entrance; the Blender diorama as first frame stays a later upgrade.
6. Order storage: the existing user preferences if the backend has a suitable field; otherwise device-local now and the need is recorded in `2026-12-15_marketplace-order-backend-needs.md`.
7. Low-end Android budget (no reference phone named): a 2 GB RAM, 8x A53 class phone at 60 Hz. Idle marketplace at most 2 animated scenes at once on Lite, none on Still; dive under 16.6 ms per frame at p90 on Lite; first-launch tier test decides Full or Lite.
8. Benchmark screenshots remain an open item.
9. Icons: existing Hugeicons names already used in the app.
10. Doodles: three, upper tone only, as in the mock.
