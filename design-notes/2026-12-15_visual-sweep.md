# Visual sweep, 15 Dec 2026

Scope: the key screens of the app rendered by the sweep capture
(`AZM-frontend/test/captures/visual_sweep_capture_test.dart`, PR #323) at 360x640,
390x844 and 412x915, light and dark, at 1.3x text, motion off, fixture data. Home,
chat list, a chat, Marketplace home, the five vertical entrances (Eat, Shop, Stay,
Ride, Fuel), cart, Convert, Send (the pay sheet), wallet pass, Settings, Azaman ID,
Loyalty Cards, Set up your account. Images are in `images/visual-sweep/before` (the
state of `main` at 5ae1f8a9) and `images/visual-sweep/after` (with the fixes below).
File names are `<screen>_<size>_<mode>.png`.

Method note: the benchmark comparisons below are from my knowledge of Cash App,
Revolut, Uber Eats, Airbnb, Uber, WhatsApp, Apple Wallet and OPay as shipped; I did
not capture those apps today. The frames are still pictures, so motion findings come
from reading the code, not from watching it.

## Defects found

Status: FIXED = a PR is open or merged; OPEN = not fixed in this sweep.

| # | Screen | Defect | Benchmark | Status |
|---|---|---|---|---|
| 1 | Loyalty Cards | The stamp button printed the literal text `$stampsCollected / $stampsRequired stamps` (escaped dollar signs). A visible bug on every unfinished card. | Starbucks, Apple Wallet passes show real counts | FIXED #326 |
| 2 | Loyalty Cards | Flat grey page, not two-tone; circle business avatars; card-coloured glow shadow; unknown stamps and points shown as 0; failed load was a bare line with no retry; 40dp buttons; list entrance ignored reduced motion; empty business name crashed the initial. | Apple Wallet: one clear card per programme, no glow | FIXED #326 |
| 3 | Azaman ID | `AZM-123-456-789` wrapped its last digit onto a second line at 1.3x on 360 wide. An identifier must be one line. | Revolut and Cash App scale card and account numbers down | FIXED #324 (merged) |
| 4 | Friend chat | A conversation with no messages was a blank ground; a failed first load looked identical to empty. | WhatsApp and Airbnb messages say "no messages yet" and invite a first one | FIXED #327 |
| 5 | Chat list | "My story" label overflowed its fixed 16dp slot at 1.3x text (debug stripe in tests, clipped baseline on a phone). | WhatsApp clamps status labels | FIXED (story rail PR) |
| 6 | Chat list | First load showed a bare spinner. The Rive loader is wired into 2 files; 153 files with 235 uses draw a plain spinner. | Uber Eats and Revolut use a branded loader or skeleton | FIXED for the chat list (loader PR); rest OPEN |
| 7 | Back buttons | The two-tone frame back button is `HugeIconsSolid.arrowLeft01` (a filled triangle in a round button, matching the frame's other solid header icons); the Fuel entrance and other headers use the stroke chevron. 12 solid uses, 14 stroke uses of the same glyph in `lib`. Two back-arrow languages in one app. | Uber, Airbnb, Uber Eats: one thin chevron | OPEN: a design decision, not a bug. The frame's solid-in-circle header may be deliberate; pick one and apply it app-wide, with a Linux golden regeneration (hub, profile, money stage) |
| 8 | Home, 360x640 at 1.3x | The "Recent" pill sits on top of the reminder card; the reminder title is cut to "Your reminders wil...". The large-text sheet exists for the card, but the pill overlap is a real collision. | Cash App and Revolut home keep the lower pill clear of content | OPEN: Home layout is hand-tuned (home_fit); needs an on-device check before touching |
| 9 | Marketplace entrances (Eat, Shop, Stay, Ride) | All four open the same marketplace shell. With the porthole row hidden the upper tone has roughly 100px of empty white (or black) under the search field, and the vertical is told only by one chip. No vertical identity, no hero. | Uber Eats has a hero per cuisine, Airbnb a category header, Uber a service picker | OPEN: `lib/marketplace/portholes/` is owned by another agent; reported, not touched |
| 10 | Marketplace empty state | "No businesses found: be the first to register here" with a clip-art emoji image. Honest but off-brand and says nothing about the vertical. | Uber Eats "no restaurants near you" with a map prompt | OPEN |
| 11 | Set up your account | Flat grey page, not two-tone, no doodles; offers P2P trading and Remittances (not launch verticals) and quotes USDC in the copy. | OPAY and Revolut onboarding: one tone, one question per screen | OPEN: needs an owner decision on which goals to offer |
| 12 | Wallet pass | The loading state is a full black screen with a tiny spinner and no two-tone. | Apple Wallet add-pass sheet | OPEN |
| 13 | Send (pay sheet) | Strong layout and 48dp keypad, but the page is a pastel gradient outside the two-tone language, the disabled Review button is near the ground colour in light mode (about 2:1), and on short phones the keypad rows are 46dp (`compact` row height) against the 48dp target. | Cash App keeps one calm ground and a clear disabled state | OPEN |
| 14 | Icons | 1,624 `Icons.*` uses against 813 Hugeicons uses; Material icons still show in the chat list (for example the add badge on My story). The rule is Hugeicons in the app. | All benchmark apps use one icon family | OPEN: large migration, do surface by surface |
| 15 | Press feedback | Only 2 files use the shared press widgets; 502 `InkWell` or `GestureDetector` uses give no scale or haptic feedback. | Cash App and Revolut: every tappable scales on press | OPEN |
| 16 | Page transitions | 78 raw `MaterialPageRoute` or `PageRouteBuilder` uses outside the shared transitions. | Uber and Airbnb: one transition family | OPEN |
| 17 | Cart | Only the empty state was rendered (good: two-tone, clear copy). The filled cart and checkout were not rendered by this sweep. | Uber Eats cart | UNVERIFIED |

Housekeeping: `lib/screens/messages_hub_screen.dart` (`MessagesHubScreen`) is not
referenced anywhere in the app; the real chat list is `FriendsHubScreen`. It renders
unreadably in dark mode on its own (transparent scaffold), which is harmless only
because nothing mounts it. Candidate for deletion by the owner of that area.

## What is already at benchmark level

Settings (two tone, 48dp rows, honest value pills), Azaman ID (Seal block, QR, "—" for
unknowns), the chat list (upper and lower tone, doodles fading out, Send and Request
pills), Convert (honest "no rate" copy, nothing estimated), the Fuel entrance (says
plainly that stations are not open, "—" for price). Light and dark both hold contrast
on these.

## PRs from this sweep

See the report that accompanied this note for the live table; the ones tied to the
rows above are #323 (capture), #324 (ID number), #326 (loyalty), #327 (chat empty),
plus the story rail and loader PRs.

## Next, in order

1. Row 7 (one back chevron, needs a design call first) with the Linux golden regeneration, then row 14 surface by surface starting with the chat list.
2. Row 9 once the porthole work lands: each entrance needs its own hero and an empty band that is not empty.
3. Row 15 and 16: a single press widget and a single route family applied behind a lint, so new code cannot regress.
4. Row 6: replace the remaining page-level spinners with the Rive loader or a skeleton.
5. Row 8 on a real 360x640 device.
6. Row 11 after the owner picks the onboarding goals.
