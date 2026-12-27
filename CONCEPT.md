# Traveling Kiln — Concept

Status: Brainstorming / development, started Dec 27, 2026. Store name **Traveling Kiln** — just that, no "The", no subtitle (Kelly, Dec 27, 2026; "Kiln" remains the internal working name and this folder's name). The name sells the journey through pottery traditions; the store listing's first lines will sell the layer-order puzzle. Framing: the kiln travels from tradition to tradition (world map as a journey), sleeping cat along for the ride. Fourth in the App Studio lineup after Toy Workshop, Unfold, and Purl (Kelly, Dec 27, 2026), with a 5-level prototype soon to test the feel before further investment. iPhone first, then Android, per Kelly's studio platform order. No ads, per studio direction.

Mockup: `~/workspace/imagine_media/media-generation-portrait-iphone-mobile-game-ga-0-f05ff1e1-396c-45b4-bacd-17c51d49ab07.webp`
(Mockup is mood/UI only — a playable board would be simpler, with larger touch targets.)

## Core idea (Kelly, Dec 27, 2026)

The challenge is putting the colors in the right order. Layers of glaze cover what is beneath them where they overlap, so the finished artwork is a record of the sequence it was painted in.

Example from the mockup: the vase appears to have two separate cream/white bands, but they are really one cream base layer showing through between the coral and mustard waves painted over it. If the cream were painted after the waves, it would cover them. So cream must go first — and the player has to deduce that from the finished piece.

Reading the clues: at every boundary, the color with the clean edge over its neighbor was painted later; the color that gets covered was painted earlier.

## Why this is the game

- Turns decorating into a logic puzzle: reconstruct the painting sequence from the finished vessel.
- Distinct from Toy Workshop (sliding bricks), Unfold (paper folding), and Purl (yarn word tangle). Fourth material in the studio family: clay.
- Difficulty can grow honestly: more layers, the same color used at two different points in the sequence (e.g. cream base early, cream dots late), translucent glazes that blend where they overlap, wax resist that protects an area from the next layer, stencils/masks, metallic rims, and firing that shifts wet-glaze colors to their fired colors.

## Locked decisions

1. **Applying a layer (Kelly, Dec 27, 2026, revised same day after playing): drag from the glaze pot to the work-in-progress clay pot, and that color's whole design layer sweeps around the vessel on drop.** Kelly prefers clicking/touching and dragging from the color pot to the vessel instead of just tapping. Drag must feel physical: pot lifts immediately, glaze follows the finger, vessel responds as the drag nears, drop applies with the sweep, dragging away cancels cleanly, no jitter, no iOS callout. The puzzle stays purely about order; the player never paints individual regions. Implications:
   - No glaze is preselected at level start, and pot order is shuffled so the first needed layer is never handed to the player by default (Kelly's Unfold finding, Dec 26, 2026: too easy at 3–4 colors, first needed color too often preselected).
   - A color used twice in one sequence appears as two pots distinguished by pattern (e.g. cream base vs. cream dots), so each pot is one layer instance.

2. **Mistake handling (Kelly, Dec 27, 2026): limited scrapes, then the clay cracks.** Real stakes over cozy unlimited undo. Each scrape removes the last layer and leaves a visible hairline crack on the vessel, so the cost is seen, not just counted. When scrapes run out and the player scrapes again (or paints wrong with none left — exact trigger TBD), the vessel cracks and the level restarts with a fresh blank. Stars: clean run earns 3; exact star/scrape relationship TBD with the allowance decision.

3. **Scrape allowance (Kelly, Dec 27, 2026): fixed 3 scrapes every level.** Tutorial generous while learning. More layers in later levels makes the same allowance naturally tighter.

4. **Target visibility (Kelly, Dec 27, 2026): order card always visible.** Tap to enlarge and rotate the target to study the back and every overlap boundary. Pure deduction, not memory. Memorize-then-paint reserved as a possible hard/daily twist.

5. **Worlds (Kelly, Dec 27, 2026): pottery traditions around the world.** Each world is a tradition with its own vessel shapes, palette, and pattern language; original patterns inspired by, not copied from, each tradition. Finished vessels collect on a shelf by world. Draft ladder (order/mechanics still to settle):
   1. Home Studio — learn plain opaque layers (the mockup's world).
   2. Talavera-inspired brights — bold patterns, first special mechanic.
   3. Delft blue-and-white — fine linework on white.
   4. Moroccan geometry — repeating geometric patterns.
   5. Japanese raku — earthy, crackle, firing effects.
   6. Later candidates: Greek-inspired, Pueblo-inspired earth tones, South African earthenware.
   - **Fantasy kilns and other styles (seasons etc.) come later as purchases or updates (Kelly, Dec 27, 2026)** — e.g. Dragon Kiln, Crystal Cave, Midnight Kiln as post-launch world packs, not part of the launch traditions ladder. If any are paid, the store listing must state the free scope in its first lines (studio rule), and the monetization decision below must settle how Kiln's model sits beside Toy Workshop/Purl (all main levels free) vs. Unfold (paid puzzle packs).

6. **First special mechanic (Kelly, Dec 27, 2026): same color twice in one sequence.** E.g. cream base early and cream dots late, as two pattern-distinguished pots; swapping them fails both ways (dots buried under the wave, or base covering everything). Introduced after plain opaque layers, draft placement in the Talavera world. Teaches that pots are layers, not colors.

## Gameplay layout foundation (Kelly, Dec 27, 2026)

The foundation gameplay image (`design-assets/foundation-gameplay-layout.jpg`, the Kiln
Level 12 mockup) is the agreed outline moving forward: **a reusable pottery platform —
the pottery wheel plate — that the work-in-progress pot sits upon**, the same foreground
stage in every level and world. **In the distance, the scenery changes for the
location/world** (studio, Talavera courtyard, Delft canal, etc.). Order card top-right,
glaze pots along the bottom, Scrape and Fire controls. Scenery is a distant backdrop
behind the platform, never the surface the pot sits on. Corrections from the mockup
still apply: name is Traveling Kiln, Scrape panel much smaller, no color-dot row on the
order card.

## Later mechanic ladder (draft placement, not yet locked)

- **Wax resist** (draft: Delft blue-and-white) — a wax layer protects an area so the next glaze cannot stick there, leaving the earlier color showing through in that shape.
- **Translucent blending** (draft: Moroccan geometry) — a see-through glaze tints what is beneath (teal over mustard reads green), so order changes the resulting color. Needs colorblind-safe pattern cues too.
- **Firing color-shift** (draft: Japanese raku) — wet glaze colors differ from fired colors on the order card; player works from a small wet→fired chart.

7. **Daily shape (Kelly, Dec 27, 2026): Daily Order + weekly matching set.** One vessel a day, same for everyone, streak with an earnable freeze, past dailies in an archive. Each week's seven vessels form a matching set (tea set, vase family) that collects on a shelf — finishing the set is the weekly goal.

8. **Monetization shape (Kelly, Dec 27, 2026): all traditions worlds + Daily Order free; sell fantasy/other-style packs and cosmetics.** Same promise as Toy Workshop/Purl. Studio constants: no ads ever, native StoreKit 2 (Google Play Billing on Android), locked content visible from level 1, free scope stated in the listing's first lines, nothing pay-to-win, optional credits earnable and never hard-blocking replay.

9. **Price lineup approved (Kelly, Dec 27, 2026)** — as drafted below, matched to the studio's other games.

- **Fantasy/other-style world packs:** $1.99 each (Dragon Kiln, Crystal Cave, Midnight Kiln…), one-time, restorable. A future "Unlock All Fantasy" bundle can follow Unfold's $5.99 shape once 3+ packs exist.
- **Cosmetic packs:** $1.49–$1.99 (studio themes, shelf styles, kiln skins), one-time, restorable.
- **Tool credits** (one credit = one hint revealing the next correct layer, or one extra scrape): 10/$0.99, 35/$1.99, 100/$3.99 — Unfold's hint pricing. Earnable in play.
- **Starter Bundle:** $2.99 one-time (30 tool credits + a cosmetic studio theme; cosmetic restorable, credits consumable — same StoreKit split as Unfold's Starter).
- **Supporter Bundle:** $5.99 one-time (golden kiln collectible, supporter badge, tool credits, one cosmetic pack included) — Purl's Cozy Supporter shape.

## Name research (Dec 27, 2026 web/App Store search)

Plain **"Kiln" is crowded/taken**: Double Fine's pottery party brawler *Kiln* released Apr 23, 2026 (PS5/Xbox/PC); on iOS there are already *Kiln: Ceramic Puzzle* (ceramic traditions tile game — closest theme), *Kiln: Pottery Wheel*, *Glaze Kiln*, *Kiln Spin*. "Underglaze" is also taken (Android tile puzzle, historical tile traditions). The pottery-puzzle shelf is busy (Afterglaze, Kaolin, Still Clay), so the name should signal our difference: layer-order deduction.

Candidates with no exact game hit in search:
- **Glaze Order (Drizzle's recommendation)** — double meaning: the customer's order card, and the order the glazes must go on. Says the mechanic in two words.
- **Coat by Coat** — warm, plainly about layers, less pottery-specific.
- **Ember & Clay** — cozy studio brand feel, says nothing about the puzzle.
- Keep **Kiln** as the internal/working name regardless; store name is the decision. Final availability still needs an App Store Connect / Google Play name check at submission time — search absence is not proof.

### Name brainstorm (Dec 27, 2026)

- Mechanic-forward: **Glaze Order**, **Beneath the Glaze** (no exact hit found), **First the Cream** (from Kelly's own example — memorable, subtitle explains), What Went First?, Layer Order, The Bottom Layer, Hidden Coat, Order of Coats, Painted in Order.
- Cozy studio: **Coat by Coat**, Ember & Clay, Cat & Kiln / Miso's Kiln (the mockup's sleeping cat as mascot, Purl-style), The Potter's Shelf, Pots & Orders.
- World/travel: **The Traveling Kiln** (no exact hit found), Kilns Around the World, Around the Wheel, Passport to Pottery.
- Punny: Pot Luck, Cracked It, Slip Happens (slip = liquid clay), Dip Happens, Glaze Craze, Kiln Time.
- Avoid (already used): Crackle (itch pottery idle), Kilnfolk (itch), Underglaze (Android tile puzzle), plain Kiln (Double Fine + several iOS apps).
- Shortlist: Glaze Order, Beneath the Glaze, First the Cream, Coat by Coat, The Traveling Kiln.

## Competitor check (Dec 27, 2026, App Store listings read)

Closest existing games and their core verb:
- **Kiln: Ceramic Puzzle** — lay tiles on an 8×8 wall; match 2×2 of one ceramic tradition to bloom an ornament. Traditions, commissions, no timers/lives. Verb: *match*.
- **Afterglaze** — block puzzle revealing a tile panel; 15 tradition worlds (Talavera, Delft…), daily panel same for everyone, collections. Verb: *place/clear*.
- **Kaolin: Glaze Sort Puzzle** — water-sort with vessels; daily piece, kiln streak, shelf, weekly orders, showcase, glaze book, glaze symbols for colorblind players. Verb: *sort*.
- **Glaze Kiln** — rack color-sorting, 50 puzzles. Verb: *sort*.
- **Kiln: Pottery Wheel / Still Clay / Kilnhollow** — shape clay on a wheel, decorate freely, fire, collect/sell; orders and studio growth. Verb: *shape/decorate*.
- **Stone & Glaze** — drop-and-merge in a bowl, daily bowl, shelf. Verb: *merge*.
- **Underglaze (Android)** — daily tile floors from historical traditions. Verb: *lay tiles*.

**Verdict:** similar in theme and meta (traditions, daily, shelf, orders, weekly goals, cozy/no-ads positioning) — that shelf is crowded. **Different in core mechanic:** none of the closest checked games asks the player to reconstruct the order layers were painted in from overlaps on a finished vessel. Their verbs are match/sort/place/shape/merge; ours is *deduce the sequence*. Same-color-twice, wax resist, translucent blending, and firing shift all deepen that one verb, which none of them have.

### Best mechanics to adapt and improve (whole list approved by Kelly, Dec 27, 2026)

- From **Kaolin**: glaze symbols on every pot (colorblind-safe, pairs with pattern labels); a glaze book → our **Layer Book** (every layer type met, with the tradition it came from); showcase → shareable card of a finished weekly set. Improve: symbols encode pattern, not just color.
- From **Kiln: Ceramic Puzzle**: every move gives something back (harmony scoring), a masterpiece moment, commissions counted in moves not seconds, one plain sentence about each tradition's origin. Improve: each correct layer gets a satisfying sweep/chime and the vessel visibly comes alive; a clean run ends in a "Masterwork" firing moment; tradition facts on the shelf.
- From **Afterglaze**: daily same for everyone with streak, collections with first panel free, wallpapers. Improve: weekly matching set (already locked) plus a share card/wallpaper of the completed set.
- From **Still Clay / Kilnhollow**: customer characters behind the orders, studio that visibly grows. Improve: order cards carry a named customer and a one-line note; the shelf/studio fills as worlds complete — without simulation bloat.
- From **Kiln: Pottery Wheel**: appraisal of finished pieces, seasonal events. Improve: deterministic Masterwork appraisal from stars/scrapes (no random "legendary" pull — puzzle fairness), seasonal order events.
- Our own improvement on hints: a hint that *teaches* — it highlights the boundary clue that proves the next layer ("cream dots sit on top of coral, so dots come after coral") instead of only naming the answer.

**Fairness rule (Kelly, Dec 27, 2026, from playing prototype Level 2):** if two layers never overlap (his example: teal and yellow in Level 2), their relative order cannot be deduced and must not matter. Every pair whose order matters needs a visible overlap boundary proving it; any swap the finished vessel cannot distinguish must be accepted as correct. Firing judges the finished vessel against the order card, not the exact tap sequence — a mis-colored pot cracks in the kiln (Kelly likes this), a pot that matches the card never cracks for an equivalent order. The crack outcome is **one generic reusable popup** for every pot and level (Kelly, Dec 27, 2026) — a unique cracked scene per vessel is too much work. Chosen design: **Popup 3, kiln door with startled cat**, headline "It cracked!", button "Fresh clay" (Kelly, Dec 27, 2026; art in `design-assets/popup-options/03_Kiln_Door.png`). Reason design chosen (Kelly, Dec 27, 2026): **combination of crack-explanation versions 1 and 3** — the cat's speech bubble (blank template, version 4) carries a cute dynamic explanation of what went wrong ("Oh no — the colors didn't match the order! Coral sits on top of the cream."), and a small pinned order card on the kiln shows the current target vessel the player is supposed to be creating. **No wooden placard/plaque** (version 3's plaque is dropped), and no separate card beneath the graphic (Kelly rejected that route). Art: `design-assets/crack-explanation/` (4 versions verified Dec 27, 2026); combination mockup `design-assets/popup-final-combination.jpg`. Frustrating the player with an undeducible order is a design bug.

ChatGPT mockup set received Dec 27, 2026 (9 screens, 20MB ZIP, verified and filed in `design-assets/mockups/`): mid-level, plain/dotted cream, enlarged order card, firing, Masterwork, cracked vessel, title/loading, journey map, daily/weekly set. Style lock holds; stray Scrape button appears on Masterwork/map/daily screens — do not carry that into the build.

## Prototype (approved Dec 27, 2026 — 5 levels, feel test only)

Purpose: prove reading layer boundaries and tapping pots feels good in hand. No daily, no monetization, no worlds yet.
- Level 1: 3 layers, plain opaque, generous teaching.
- Level 2: 4 layers.
- Level 3: 5 layers — Kelly's cream-base example from the mockup.
- Level 4: same color twice (cream base + cream dots).
- Level 5: 6 layers, real difficulty.
- Included: tap-a-pot layer sweep, shuffled pots with pattern/symbol labels, order card always visible (tap to enlarge; front/back flip), 3 scrapes with visible hairline cracks, crack-and-restart when scrapes run out, teaching hint, stars, music/sound toggle, dark studio surroundings, no whitish overlay, no text selection/iOS callout, immediate tap feedback.

## Open decisions (one at a time)

1. Prototype timing (build now vs wait) — one-artifact-build-per-day rule applies.
2. Kelvin/Alfred input and launch spacing once the prototype verdict is in.

## Art inventory (Dec 27, 2026)

ChatGPT art run complete. `design-assets/` holds 215 files (~126MB): foundation layout,
9 screen mockups, misfire sequence, crack popup options + final transparent popup, core
sheets, 25 transparent bisque vessels, 48 motif bands, 8 scenery + journey map, 8 gameplay
backgrounds (reusable wheel platform, distant world scenery) + 12 transparent buttons,
UI/badges/finished vessels/weekly sets (all transparent), fantasy packs (Dragon Kiln,
Crystal Cave, Midnight Kiln), app icon, splash, promo, and 6 page mockups. ZIP rule:
fewest ZIPs, each under 25MB. GitHub repo Solid89/traveling-kiln not yet visible to the
Muse app (Dec 27, 2026) — Kelly to create/select it; image assets need a direct git push
route, connector snapshot carries text only.
