# Riftbound Draft Simulator — Build Plan

An 8-player online booster draft simulator for Riftbound (Riot's LoL TCG), with
multi-set mixed pools, a post-draft deck builder, decklist export into play
simulators, and a built-in Swiss Bo1 tournament with score reporting. Next.js on
Vercel, built to run at ~£0/month.

---

## 1. Verified research (done — don't re-litigate these)

### 1.1 Card data source: Riot's own public content API (free, no auth)

The official site `playriftbound.com` powers its card gallery from a public
Riot CMS endpoint. Verified working on 2026-08-05:

```
GET https://content.publishing.riotgames.com/publishing-content/v2.0/public/channel/riftbound_website/list/riftbound_gallery_cards?locale=en_US&from=0&limit=200
GET https://content.publishing.riotgames.com/publishing-content/v2.0/public/channel/riftbound_website/list/riftbound_gallery_sets?locale=en_US&from=0&limit=200
```

- No API key, no RSO. Returns `{ data: [...], metadata: { totalItems, totalPages, from, limit } }`.
- `totalItems: 1188` cards, 6 pages at `limit=200`.
- Locales available: `en_US`, `es-es`, `de-de`, `fr-fr`, `it-it`, `ja-jp`, `ko-kr`.
- Fallback if that host ever moves: the same payload is embedded in
  `https://playriftbound.com/_next/data/{buildId}/en-us/card-gallery.json`
  (buildId is scrapable from `/en-us/card-gallery/`; contains 1180 of the 1188
  pre-rendered). Keep this as a secondary fetcher.
- Community mirrors exist (RiftScribe REST API, Scrydex, apitcg, the
  `vikkumar2021/RiftboundCardDatabase` fetcher) — all ultimately re-scrape the
  Riot endpoint above. Going direct removes a dependency and a rate limit.

**Card schema (as returned):**

```jsonc
{
  "id": "unl-131-219",
  "collectorNumber": 131,
  "name": "Abandon",
  "publicCode": "UNL-131/219",
  "set":      { "value": { "id": "UNL", "label": "Unleashed" } },
  "cardType": { "type": [ { "id": "spell", "label": "Spell", "icon": {...} } ] },
  "rarity":   { "value": { "id": "uncommon", "label": "Uncommon", "icon": {...} } },
  "domain":   { "values": [ { "id": "chaos", "label": "Chaos", "icon": {...} } ] },
  "cardImage":{ "url": "https://cmsassets.rgpub.io/sanity/images/.../xxx-744x1039.png?accountingTag=RB",
                "accessibilityText": "full oracle text ...", "dimensions": {...} },
  "text":     { "richText": { "type": "html", "body": "<p>[Reaction] ...</p>" } },
  "tags":     { "tags": ["Jayce"] },
  "energy": "4", "might": "3", "illustrator": {...}, "orientation": "portrait"
}
```

Card types present: `unit` (629), `spell` (233), `gear` (114), `legend` (118),
`battlefield` (66), `rune` (18), and 2 token cards with an empty type array
(`unl-t04` Buff, `unl-t08` XP Tracker).

**Sets** (`collectorNumberMax` = base-set size):

| id  | name           | max | draftable |
|-----|----------------|-----|-----------|
| OGN | Origins        | 298 | yes |
| OGS | Proving Grounds| 24  | **no** — starter box set, only 5 commons, cannot fill a pack |
| SFD | Spiritforged   | 221 | yes |
| UNL | Unleashed      | 219 | yes |
| VEN | Vendetta       | 166 | yes |

**Base-set rarity counts** (includes runes/variants — filtered later):

| set | common | uncommon | rare | epic | showcase |
|-----|--------|----------|------|------|----------|
| OGN | 88 | 84 | 84 | 42 | 54 |
| SFD | 61 | 63 | 60 | 38 | 66 |
| UNL | 74 | 63 | 96 | 55 | — |
| VEN | 55 | 46 | 78 | 49 | — |

Notes that matter for pack building:
- 6 of each set's "commons" are **basic Runes** → exclude from pack pools (the
  rune slot is removed in draft anyway).
- **Battlefields are uncommons** (24 of OGN's 84) → they arrive naturally in the
  uncommon slots, which is how drafters get their 3 battlefields.
- **Legends are rare/epic** → they arrive naturally in the rare-or-better slots,
  matching the "2 rare or better, includes legends" requirement.
- Variant printings (showcase / over-numbered / signed) use starred collector
  numbers, e.g. `UNL-230*/219` with id `unl-230-star-219`, and
  `collectorNumber > collectorNumberMax`. Filter these out of the base pool.

### 1.2 Images are free to resize on Riot's CDN

`cmsassets.rgpub.io` is a Sanity image CDN and honours transform params.
Verified: the 744×1039 PNG is **827 KB** raw, **17 KB** as
`?w=280&fm=webp&q=75`. So:

- Do **not** use `next/image` optimization (that is a metered Vercel resource).
  Use plain `<img>` (or `next/image` with `unoptimized`) against
  `...png?accountingTag=RB&w={280|480|744}&fm=webp&q=75`.
- Grid thumbs at `w=280`, pack/zoom view at `w=480`, hero zoom at `w=744`.
- Cost of serving card art: £0, and it never touches our bandwidth.

### 1.3 Official pack contents

14 cards per booster: 7 commons, 3 uncommons, 1 foil (any rarity), 2 flex slots
(rare or better), plus 1 rune/token. Tournament rules require players to verify
**13 undamaged cards** after removing the rune/token — which matches the
requested model exactly.

Published odds (community-aggregated, no official rate card):
- Epic: ~1 in 4 packs, replacing a rare in a flex slot.
- Alt-art/showcase: ~1 in 12 packs.
- Over-numbered: ~1 in 72 packs; signed over-numbered ~1 in 700+.
- Foil slot: usually a common or uncommon, occasionally rare/epic.

### 1.4 Official draft rules (Riftbound Tournament Rules, Limited)

- Pods of **as close to 8 players as possible**, seated randomly.
- Each player gets **3 boosters**. Open one, remove rune/token, verify 13 cards,
  pick 1 face-down, pass the rest face-down.
- Pass direction: **pack 1 left, pack 2 right, pack 3 left**.
- Draft deck construction:
  - **Main deck ≥ 20** cards (no maximum).
  - **Domain identity**: any three domains, *or* any one domain plus the Champion
    Legend's domains. All main-deck and rune cards must fit the identity.
  - **Legend and Chosen Champion are optional.** A deck missing either is still
    legal; missing one grants **+1 card draw** in the first Beginning Phase.
  - Chosen Champion may be any Champion Unit within the identity (no name match
    required), and **signature spells need not match** the chosen champion.
  - **Runes: 12**, basic runes "from any available source" matching the identity —
    i.e. players are not limited to drafted runes.
  - **Battlefields: at least 3**, from the drafted pool or **blank** battlefields.
  - **No copy limits** — the named/signature 3-of rule does not apply.
  - **Unique is ignored** in draft.
  - Everything drafted and not in the main deck is the sideboard.

(For reference, Sealed is 6 packs and a main deck of exactly 25 — a cheap
stretch goal since it reuses the whole engine.)

### 1.5 Deck export: Piltover Archive deck codes are the standard

- **`@piltoverarchive/riftbound-deck-codes`** (npm, **v1.4.0**, Apache-2.0,
  TypeScript, `dist/index.d.ts` shipped, **zero dependencies** — verified on the
  npm registry). Public API: `getCodeFromDeck(mainDeck, sideboard?,
  chosenChampion?)` and `getDeckFromCode(code, options?)`. Format is VarInts
  (big-endian) → byte array → base32, prefixed with 4 bits format + 4 bits
  version; currently **v5**, which lifted the old copy-count caps (v1–4 capped
  main deck at 12 and sideboard at 3) — that matters because draft decks legally
  run more than 3 copies. Chosen champion is encoded from v3 onward.
- Card codes are `SET-NNN` plus an optional variant suffix (`OGN-007a`); the
  library's internal set ids are `OGN/OGS/ARC/SFD/UNL/VEN/RAD` and variants
  `0` base, `1` alt-art A, `2` signed, `3` alt-art B. Our normalised data carries
  `publicCode: "UNL-131/219"` → strip the `/total` to get the code.
- These codes import into the **Piltover Archive** deck builder and the
  **Riftbound Companion** app (which dropped its older Pixelborn/TTS importers in
  favour of deck codes).
- **Tabletop Simulator** uses a different, trivial format: space-separated card
  codes on one line, one entry per copy, e.g.
  `OGN-265-1 OGN-245-1 OGN-245-1 OGN-245-1` — consumed by the "Riftbound Importer
  Toolkit" Steam Workshop mod, which auto-builds the main deck, legend, champion,
  rune and sideboard piles.
- **Plain text** (`{qty} {card name}`, blank line between sections) is the
  human-readable interchange format; it's what silhouette-card-maker and most
  community tools accept for proxy printing.
- **Pixelborn is dead** — shut down 2025-08-07 following Riot's Digital Tools
  Policy. Don't build an exporter for it.

### 1.6 Tournament rules: Swiss and tiebreakers

From the Riftbound Tournament Rules (§409.2), tiebreakers apply in this exact
order after match points:

1. Opponents' mean match-win percentage
2. Game-win percentage
3. Opponents' mean game-win percentage
4. Random method

Also stated: Swiss pairs players against opponents they haven't already played
who share the same current record where possible; **power pairing** (final round
paired in exact standings order — 1v2, 3v4, …) is a defined option; 60 minutes
is the recommended Swiss round length. Matches are *normally* best-of-3, but
best-of-one is what we want here and is a legal round configuration.

The rules do **not** specify match point values, the round count per player
count, or bye handling. We use the standard conventions and expose them as
config: **3 / 1 / 0** for win / draw / loss, `ceil(log2(players))` rounds
(8 players → 3), and a bye counting as a match win excluded from opponents'
tiebreaker maths.

---

## 2. Architecture

### 2.1 Stack

- **Next.js 15** (App Router) + **TypeScript** + **Tailwind CSS**, deployed on
  **Vercel Hobby** (free; non-commercial, which this is).
- **Card data: static, committed JSON.** A build-time script pulls from Riot,
  normalises, and writes `src/data/*.json`. Zero runtime DB reads for cards,
  zero runtime dependency on Riot being up.
- **Room state: Supabase free tier** (Postgres + Realtime) — see 2.3.
- **Tests: Vitest** for the engine (pack generation, seat/pass maths, legality).
- No auth. A player is a nickname + a `playerId` in `localStorage`, scoped to a
  room code.

### 2.2 The cost-critical design decision: seed + picks, not stored packs

Every pack is generated by a **seeded, deterministic PRNG** (mulberry32) from
`(roundSeed, seatIndex)`. The server persists only:

- the room's `config` (sets, weights, mix mode, player count, pack count) and a
  single `seed`;
- an append-only list of picks: `(round, pickIndex, seat, cardId)`.

Any client — or the server, or a replay page — can reconstruct all 24 packs and
the exact state at any point from those two things. Consequences:

- Room rows are ~2 KB, not ~300 KB. Free tier DB is never a constraint.
- Reconnect/refresh is free: refetch picks, recompute.
- A finished draft is shareable as a permalink and fully replayable.
- Anti-cheat is a non-goal (packs are derivable client-side), which is correct
  for a friends-and-locals tool. Note it in the README and move on.

### 2.3 Realtime and persistence — recommended: Supabase

```
Client ──WebSocket──> Supabase Realtime        (fan-out: 0 Vercel cost)
Client ──POST────────> Vercel Route Handler ──> Supabase Postgres (service role)
                        validates the pick        unique constraint = authority
```

- Tables: `rooms`, `room_players`, `picks`, `decklists`, `matches`.
- **Room state machine:** `lobby → drafting → building → event → complete`.
  Decklists and match results are *real* stored state (they're player choices, not
  derivable from the seed) — but they're small: a decklist is an array of
  `{code, count}` plus identity/legend/champion refs, ~1–2 KB.
- Pick submission goes through **one** Route Handler that validates: room open,
  correct round/pickIndex for that seat, card actually in the pack that seat
  currently holds, not already picked. Insert with
  `UNIQUE (room_id, round, pick_index, seat)` so double-submits are rejected by
  the DB, not by application luck.
- Clients subscribe to Postgres Changes on `picks` filtered by `room_id`. Fan-out
  never touches Vercel, so 8 players drafting for 40 minutes costs a few dozen
  function invocations total.
- Free tier: 500 MB DB, 200 concurrent realtime connections, 2M messages/month —
  far beyond need.
- **Known caveat:** free Supabase projects pause after ~7 days of inactivity and
  need a manual/automated unpause. Mitigation: a weekly GitHub Action (free) that
  pings the project. If that is unacceptable, use the fallback below.

**Fallback (no websockets, nothing to pause): Upstash Redis + polling.** Room
state in a single Redis JSON key + a monotonic `version`. Clients poll
`GET /api/rooms/{code}?since={version}` every 1.5 s. ~13k Redis commands per
draft against a 500k/month free allowance. Simpler, slightly laggier, one less
service to keep awake. The engine is storage-agnostic, so this is a
swap of one adapter file (`src/server/store.ts`).

Rejected: raw SSE/WebSocket on Vercel (serverless functions can't hold
connections cheaply, and in-memory state breaks across instances); Pusher/Ably
(free tiers fine but another account and lower ceilings than Supabase).

### 2.4 Repo layout

```
src/
  data/                     # generated, committed
    sets.json               # id, name, collectorNumberMax, draftable, pool stats
    cards.json              # normalised base cards, all sets
    pools/{OGN,SFD,UNL,VEN}.json   # pre-split draft pools by rarity
  lib/
    rng.ts                  # mulberry32 + seeded shuffle/sample, no dupes
    cards.ts               # types, loaders, indexes (byId, bySet, byRarity)
    packs.ts                # generatePack(setId, seed) -> Card[13]
    assign.ts               # setForSeatRound(): multi-set rotation
    draft.ts                # seats, pass direction, pack-holder maths, state
    bots.ts                 # heuristic auto-pick
    deck.ts                 # domain identity + legality checks
    export.ts               # deck code / TTS / plain text / JSON exporters
    swiss.ts                # pairings, byes, points, tiebreakers, standings
  server/
    store.ts                # storage adapter (supabase | upstash)
    validate.ts             # server-side pick + result validation
  app/
    page.tsx                # landing: create / join
    draft/[code]/page.tsx   # draft table
    deck/[code]/page.tsx    # deck builder
    event/[code]/page.tsx   # tournament: pairings, reporting, standings
    solo/page.tsx           # local draft vs bots, no backend
    api/rooms/route.ts      # create
    api/rooms/[code]/join/route.ts
    api/rooms/[code]/start/route.ts
    api/rooms/[code]/pick/route.ts
    api/rooms/[code]/deck/route.ts       # submit / update decklist
    api/rooms/[code]/event/start/route.ts
    api/rooms/[code]/event/report/route.ts   # submit + confirm a match result
    api/rooms/[code]/event/round/route.ts    # host: advance / re-pair / drop
scripts/
  fetch-cards.ts            # Riot -> src/data/*.json
  validate-pools.ts         # asserts every draftable set can fill a pack
```

---

## 3. Core algorithms

### 3.1 Pack generation

Pool per set, after filtering (`scripts/fetch-cards.ts` bakes these):

- exclude `cardType` = `rune`, exclude token cards (empty type array);
- exclude variants: `collectorNumber > set.collectorNumberMax` or starred
  `publicCode` / `-star-` in id;
- bucket the remainder by rarity → `common`, `uncommon`, `rare`, `epic`.

`generatePack(setId, seed)` → exactly 13 cards, **no duplicates within a pack**:

| slot | count | contents |
|------|-------|----------|
| commons  | 7 | sample from `common` |
| uncommons| 3 | sample from `uncommon` (this is where battlefields come from) |
| foil     | 1 | `foil: true`; rarity roll — default 80% common / 20% uncommon |
| flex     | 2 | each slot: 12.5% `epic`, else `rare` (≈23% of packs contain an epic, matching "1 in 4") |

All probabilities live in one exported `PACK_CONFIG` object so they can be tuned
without touching logic:

```ts
export const PACK_CONFIG = {
  commons: 7, uncommons: 3, flex: 2,
  foil: { common: 0.80, uncommon: 0.20, rare: 0, epic: 0 },
  flexEpicChance: 0.125,
  showcaseUpgradeChance: 0,   // optional cosmetic flavour, 1/12 if enabled
};
```

Foil and showcase are cosmetic only — they never change a card's draftability or
legality, they just render with a treatment. No rune/token slot is generated at
all, per the requirement.

### 3.2 Multi-set assignment

For `P` seats, `R` rounds (3), and selected sets `S` with optional integer
weights, expand the weights into a pattern (weights 1:1 → `[A,B]`; 2:1 →
`[A,A,B]`) and index it by seat + round:

```ts
setForSeatRound(seat, round) = pattern[(seat + round) % pattern.length]
```

With sets A, B this yields exactly the requested behaviour:

| seat | pack 1 | pack 2 | pack 3 |
|------|--------|--------|--------|
| 0 | A | B | A |
| 1 | B | A | B |
| 2 | A | B | A |
| 3 | B | A | B |

Three sets, 8 players: seat 0 = A/B/C, seat 1 = B/C/A, … Each seat sees a mixed
sequence, and each *round* has the sets spread as evenly as `P mod |pattern|`
allows (with 8 players and 3 sets: 3/3/2 in a round, and totals across all 24
packs land within one pack of even). Because a pack keeps its set as it is
passed, a seat opening set A will receive a set B pack next — pools stay genuinely
mixed rather than segregated by round.

`mixMode` options, default `rotate`:
- `rotate` — the table above (recommended, matches the spec).
- `perRound` — round 1 all set A, round 2 all set B (some locals prefer this).
- `random` — seeded random per pack, weights respected in expectation.

### 3.3 Seats, passing, and who holds which pack

- Seats `0..P-1` clockwise. Round direction: `+1` (left) for rounds 1 and 3,
  `-1` (right) for round 2.
- At pick `n` (1-indexed) of round `r`, seat `s` holds the pack **opened by**
  seat `(s - (n-1) * dir) mod P`, minus the `n-1` cards already taken from it.
- Picks are simultaneous; the pick index advances only when all `P` seats have
  submitted. Round ends after 13 picks; the draft ends after 3 rounds.
- **Pick timer** (default 60 s, configurable/off): on expiry the bot heuristic
  auto-picks so one AFK player can't stall seven others.
- Empty seats are filled by bots at start, so a pod of 4 friends can still run a
  proper 8-seat draft.

### 3.4 Bot picking (`bots.ts`)

Deliberately simple and explainable, not a real drafting AI:

1. Score every card in the pack: base by rarity (legend/epic > rare > uncommon >
   common), plus a bonus for domain overlap with the bot's pool so far, plus a
   small curve-shaping nudge (avoid a fourth 6-energy card), plus a bonus for the
   bot's first 3 battlefields.
2. Take the max, break ties with the seeded RNG.

Bots are deterministic given the seed, which keeps replays honest.

### 3.5 Deck legality (`deck.ts`)

Given a pool and the player's choices, compute:

- `identity`: `union(legend?.domains ?? [], extraDomains)` capped at 3 domains.
  Two entry paths in the UI — pick a legend then add domains up to 3, or pick 3
  domains with no legend.
- Errors (block export): main deck < 20; any main-deck or rune card with a domain
  outside the identity (a two-symbol card needs **both** inside); rune deck ≠ 12;
  battlefields < 3; chosen champion not a Champion Unit inside the identity.
- Warnings (allow): no legend and/or no chosen champion → "legal; you draw +1
  card in your first Beginning Phase".
- Explicitly **not** enforced: 3-copy limit, Unique, signature-spell name match.
- Runes: offer the 6 basic runes as an unlimited palette (identity-filtered) plus
  any drafted runes, so a player can always reach 12.
- Battlefields: offer "blank battlefield" placeholders so a player who drafted
  fewer than 3 can still finish a legal deck.

### 3.6 Deck export (`export.ts`)

Four exporters off one internal `Deck` object, each a copy-to-clipboard button
with a one-line "where this goes" caption:

| target | format | notes |
|--------|--------|-------|
| **Piltover Archive / Riftbound Companion** | deck code (base32) via `@piltoverarchive/riftbound-deck-codes` | primary. `getCodeFromDeck(mainDeck, sideboard, chosenChampion)`. v5 codes, so >3 copies encode fine |
| **Tabletop Simulator** | `OGN-265-1 OGN-245-1 OGN-245-1 …` — space-separated codes, one entry per copy | paste into the Riftbound Importer Toolkit mod's notebook |
| **Plain text / proxies** | `3 Stupefy` lines, blank line between legend / main / battlefields / runes / sideboard | pasteable anywhere; also the silhouette-card-maker input |
| **Our own permalink** | compact JSON in the URL or a `decklists` row | re-import into this app, share read-only |

Draft-specific edge cases to handle explicitly:

- **>3 copies** — legal in draft, and fine in deck-code v5. Warn on export only if
  the user has selected a v1–v4 code (we won't).
- **Blank battlefields** — not real cards, so they cannot be encoded. Omit them
  from the deck code and emit `3 Blank Battlefield` in the text export, with an
  on-screen note that the target sim needs them added manually.
- **No legend / no chosen champion** — legal in draft; chosen champion is optional
  in the code format, so just omit.
- **Sideboard** = the whole unused pool, exported as its own section so a group can
  keep drafting-then-rebuilding between rounds.
- Round-trip test in CI: every exporter's output for a set of fixture decks must
  decode back to the same card multiset (deck code via `getDeckFromCode`, text and
  TTS via our own parsers).

### 3.7 Swiss tournament (`swiss.ts`)

**Entry.** When the draft finishes, everyone lands on the deck builder and the room
sits in `building`. Each player hits **Submit deck** (blocked while legality
errors exist). Once all active players have submitted — or the host force-starts,
or the optional build timer expires — the room moves to `event` and round 1 is
paired. The host can drop a no-show, and bots submit a deck automatically so a
part-bot pod can still run an event among the humans.

**Match format: best-of-one**, per the requirement. Result options are
`win / loss / draw`, which for Bo1 is a 1–0, 0–1 or 0–0 game record.

**Points and rounds.** 3 for a win, 1 for a draw, 0 for a loss. Default round
count `ceil(log2(players))` — 8 players → 3 rounds, 4 → 2, 16 → 4 — overridable by
the host.

**Pairing algorithm** (deterministic from the room seed, so it's replayable):

1. Sort players into brackets by current match points.
2. Shuffle within each bracket with the seeded RNG (round 1 = a pure seeded
   shuffle, since everyone is 0–0).
3. Pair top-down inside a bracket; if a pairing would be a **rematch**, swap with
   the next candidate, and if the bracket exhausts, backtrack and float a player
   down to the next bracket.
4. Odd player count → the lowest-standing player who has not already had a bye
   gets the **bye**: 3 points, recorded as a match win, and **excluded from
   opponents' tiebreaker averages**.
5. Optional **power pairing** for the final round (exact standings order, 1v2 /
   3v4 …) per the tournament rules — host toggle, default off for casual pods.

**Standings and tiebreakers**, in the official §409.2 order:

1. match points → 2. opponents' mean match-win % → 3. game-win % →
4. opponents' mean game-win % → 5. seeded random (stable, so the table never
   reshuffles on refresh).

A configurable **minimum win-percentage floor** (the MTG-style 33% convention) is
included but **off by default**, since the Riftbound rules don't specify one.

**Result reporting** — the cheap fix for "both players reported a win":

- Either player in a match submits the result; the opponent sees a confirm prompt.
- Confirmed results lock the match and update standings live over the same
  Supabase channel.
- Conflicting submissions flag the match for the host, who can set any result
  outright. The host can also correct a confirmed result (audit-logged in the row).
- A round advances when every match is confirmed, or when the host forces it
  (unfinished matches → draw, matching how a real timed round resolves).

**Finish.** Final standings with a champion callout, plus a shareable read-only
results permalink. Every player's decklist is viewable and exportable from the
standings table — the thing locals actually want after a draft night.

---

## 4. Screens

1. **Landing** — Create draft / Join by 4-letter code / Solo vs bots.
2. **Create** — multi-select draftable sets (OGN, SFD, UNL, VEN) with per-set
   weight steppers, live preview of the seat×round set grid, players 2–8, packs
   per player (default 3), pick timer, "fill empty seats with bots".
3. **Lobby** — room code + copy link, seated players, host starts.
4. **Draft table** — current pack as a card grid (set badge, rarity gem, foil
   treatment), hover/tap to zoom, click to pick with confirm-on-mobile; side rail
   with my pool grouped by domain, live energy curve, battlefield/legend counters;
   header with round, pick n/13, pass direction arrow, timer, and per-seat
   "picked / thinking" dots.
5. **Deck builder** — pool ⇄ main deck, filter by domain/type/energy/rarity,
   identity picker, rune builder (12), battlefield picker (3+), live legality
   panel, energy curve; **export drawer** with the four targets from 3.6 (deck
   code, TTS line, plain text, permalink) each one click to clipboard; **Submit
   deck** button plus a "waiting on N players" strip so the pod can see who is
   still building.
6. **Tournament** (`/event/[code]`) — round header (round n of m, Bo1, timer if the
   host set one); **my match** card front and centre: opponent name, table number,
   Win / Loss / Draw buttons, then a "waiting for opponent to confirm" state or a
   confirm prompt if they reported first; full pairings list; live **standings
   table** (points, record, OMW%, GW%, OGW%); host controls (advance round, force
   result, drop player, re-pair). Final round shows a champion banner and every
   player's decklist with export buttons.
7. **Draft recap** — all 8 pools revealed after the draft ends, plus a replay
   scrubber (free, thanks to seed + picks).

---

## 5. Testing strategy

Testability is an architectural constraint here, not a phase at the end. The whole
game engine is a pure function of `(config, seed, picks)` — see 2.2 — which means
every rule in this document can be verified without a browser, a database, or a
network call.

**The rule that makes it work:** nothing in `src/lib/` may import `react`, `next`,
or a store adapter, and nothing in `src/lib/` may call `Date.now()`,
`new Date()` or `Math.random()`. Time and randomness are injected (the seeded
RNG and a `clock` param). Enforced by ESLint `no-restricted-imports` /
`no-restricted-properties` so it can't rot.

### 5.1 Layers

| layer | tool | what it covers |
|-------|------|----------------|
| Unit | Vitest | rng determinism, pack slot composition, `setForSeatRound` tables, pass/holder maths, domain-identity legality, each exporter, swiss points & tiebreakers |
| Property-based | Vitest + fast-check | invariants over thousands of random seeds/configs (see 5.2) |
| Golden fixtures | Vitest snapshots | a recorded 8-player 3-set draft (`seed` + picks) must reconstruct byte-identical packs |
| Data contract | `scripts/validate-pools.ts` | the committed card JSON is actually draftable |
| Integration | Vitest + in-memory store | full room lifecycle through the Route Handlers, no Supabase |
| E2E | Playwright | solo draft → legal deck → deck code; 2-context multiplayer room → tournament → reported result |
| A11y | `@axe-core/playwright` | draft table, deck builder, event screen |

### 5.2 The invariants worth property-testing

Pack/draft:
- every generated pack has exactly 13 cards, 7/3/1/2 by slot, and **no duplicates**;
- every card in a pack belongs to that pack's set pool and is never a rune, token
  or variant printing;
- a full simulated draft (bots, any `P` 2–8, any set combination/weights, any mix
  mode) consumes exactly `13 × packs × P` cards, hands each seat exactly
  `13 × packs`, and never lets two seats take the same physical card;
- with equal weights and `P % |sets| == 0`, each set's pack count is exactly
  `packs × P / |sets|`; otherwise it's within one pack of even;
- pack 1 passes left, pack 2 right, pack 3 left, and after 13 picks every pack has
  visited every seat exactly once.

Deck/export:
- a legality-clean deck stays clean through a serialise → deserialise round trip;
- every exporter round-trips to the same card multiset (deck code via
  `getDeckFromCode`, text and TTS via our own parsers);
- identity checking rejects any two-domain card with one domain outside identity.

Swiss:
- no player is ever paired with the same opponent twice;
- no player receives two byes;
- total match points always equal `3 × decided_matches + 2 × draws` (+3 per bye);
- standings are a **total order** for a given seed (no flapping on refresh);
- with `P` players and `ceil(log2(P))` rounds, someone always finishes undefeated
  or the draw count explains why.

### 5.3 Engine versioning (a testing concern that bites later)

Shared permalinks reconstruct packs from a seed. Any tweak to `PACK_CONFIG` or the
RNG silently changes what an old link renders. So: rooms store an
`engineVersion`, generators are keyed by it, and each version keeps its golden
fixture forever. Changing pack odds means adding a version, not editing one — the
golden test fails loudly if you forget.

### 5.4 Fixtures and helpers

- `src/test/fixtures/` holds a trimmed pool (~40 cards per set) so unit tests
  don't load 1188 cards, plus one full real-data fixture for the golden test.
- `makeDeck()`, `makeRoom()`, `simulateDraft(seed, config)` builders keep test
  bodies about the assertion. `simulateDraft` doubles as the fuzz driver and as a
  perf smoke test (a full 8-seat draft should run in single-digit ms).
- The bot picker is a test asset as much as a feature: it's what makes headless
  full-draft simulation possible.

### 5.5 Data-source contract tests

`scripts/validate-pools.ts` runs twice, with different failure semantics:

- **In CI, offline, against the committed JSON** — must pass: every draftable set
  has ≥7 commons / ≥3 uncommons / ≥2 rares / ≥1 epic after filtering; no duplicate
  ids; every rarity and type id is one we know; every card has an image URL; card
  counts are within tolerance of `collectorNumberMax`.
- **On a monthly schedule, online, against Riot's live endpoint** — allowed to
  fail: it opens a PR with refreshed data, or an issue if the schema moved. A
  broken upstream never breaks the deployed site, because the data is committed.

### 5.6 CI (GitHub Actions, free on public repos)

`typecheck → lint → unit + property (coverage gate) → integration → build → e2e`,
plus `validate-pools` and secret scanning. Node 20, npm cache. Coverage thresholds
apply to `src/lib/**` only (target 90% lines/branches) — that's where the rules
live; UI coverage is not a useful number to chase.

---

## 6. Security and secrets (open-source from commit one)

The repo is public, so the working assumption is that **everything committed is
world-readable forever**. Nothing sensitive goes in the codebase — not in
comments, not in tests, not in fixtures, not in a "temporary" script.

### 6.1 Where configuration lives

| where | what |
|-------|------|
| `.env.local` (git-ignored) | local development values |
| Vercel project env vars | preview + production values |
| GitHub Actions secrets | anything CI needs (nothing, at first) |
| `.env.example` (committed) | the **key names only**, with placeholder values and a comment each |

### 6.2 Variables

```
NEXT_PUBLIC_SUPABASE_URL         # public by design
NEXT_PUBLIC_SUPABASE_ANON_KEY    # public by design — safe ONLY if RLS is on
SUPABASE_SERVICE_ROLE_KEY        # SERVER ONLY. full DB bypass. never NEXT_PUBLIC_
NEXT_PUBLIC_SITE_URL             # for permalinks / OG images
# fallback store, if the Upstash path is ever taken:
UPSTASH_REDIS_REST_URL
UPSTASH_REDIS_REST_TOKEN         # SERVER ONLY
```

The `NEXT_PUBLIC_` prefix is the whole security boundary in a Next.js app: those
values are inlined into the client bundle. A service-role key given that prefix by
accident is a total compromise of the database, so:

- `src/env.ts` parses `process.env` with zod at boot and exports **two** objects,
  `serverEnv` and `clientEnv`. Server-only keys exist only on `serverEnv`, which
  is imported exclusively from `src/server/**` and Route Handlers.
- Missing or malformed vars fail fast at startup with a readable message, rather
  than producing a runtime 500 in front of eight people mid-draft.
- A unit test asserts no server-only key name appears in `clientEnv`'s schema, and
  a build-time grep asserts no server-only key name appears in `.next/static/**`.

### 6.3 RLS is what makes the anon key safe

The Supabase anon key is published in the client bundle by design. It is only
harmless if Row Level Security is actually on:

- migrations live in `supabase/migrations/` (committed — SQL contains no secrets);
- **every** table has RLS enabled, with `select` policies scoped to a room and
  **no** client-side `insert`/`update`/`delete` policies at all;
- all writes go through Route Handlers using the service-role key, which is where
  pick and result validation already lives;
- a checklist item in the PR template plus a smoke test that an anon client
  attempting a direct `insert` into `picks` is rejected.

### 6.4 Hygiene mechanics

- `.gitignore` covers `.env*` with an `!.env.example` exception, `node_modules`,
  `.next`, `coverage`, `playwright-report`, `.vercel`.
- Enable GitHub **secret scanning + push protection** on the repo (free for public
  repos) — it blocks a push containing a recognised credential.
- A `husky` pre-commit hook runs lint-staged plus a staged-diff scan for
  `SUPABASE_SERVICE_ROLE|sk_live|BEGIN [A-Z ]*PRIVATE KEY|eyJ[A-Za-z0-9_-]{20,}`.
- No PII to leak by design: a player is a nickname plus a random `playerId`. No
  emails, no accounts, no analytics with identifiers.
- If a key ever does leak, the fix is **rotate it in Supabase**, not rewrite git
  history. Documented in `README.md` so nobody wastes an evening on a rebase.
- `README.md` carries the Riot IP disclaimer: unofficial fan project, card names /
  text / art are Riot Games' property, art is hotlinked rather than rehosted.

---

## 7. Milestones

| # | Deliverable | Notes |
|---|-------------|-------|
| 0 | Scaffold + data pipeline + test harness | `create-next-app`, Tailwind, Vitest + fast-check + Playwright, ESLint determinism rules, `src/env.ts`, `.env.example`, husky hook, GitHub Actions CI, `scripts/fetch-cards.ts`, committed JSON, `validate-pools.ts` |
| 1 | Draft engine, pure + tested | `rng`, `packs`, `assign`, `draft`, `bots`; tests for pack composition, no-dupes, seat/pass maths, and the A/B/A ↔ B/A/B assignment table |
| 2 | **Solo draft vs bots** | No backend at all. Proves the whole UX and engine end-to-end, and is a genuinely useful product on its own |
| 3 | Deck builder + legality | Also usable from a solo draft |
| 4 | **Exporters** | `export.ts` + deck-code lib, TTS, plain text, permalink; CI round-trip tests. Ships with milestone 3's UI drawer |
| 5 | Rooms + realtime multiplayer | Supabase, Route Handlers, validation, reconnect, timers, `building` state + deck submission |
| 6 | **Swiss tournament** | `swiss.ts` pure + tested (pairings, rematch avoidance, byes, tiebreakers), event screen, two-sided result reporting, host controls |
| 7 | Polish | Recap/replay, mobile pass, spectate, keyboard nav, a11y, OG images for results/decks |
| 8 | Stretch | Sealed (6 packs, exactly 25 main), Bo3 option, cube/custom pools, i18n via the locale param, top-cut bracket after Swiss |

Milestones 0–4 need no accounts or services — a solo draft that ends in an
exportable, sim-ready decklist is a complete product. Multiplayer and the
tournament build on top of it.

`swiss.ts` is worth testing hard because it's the part that will embarrass you in
front of eight people: property-test that no player is ever paired twice, that
byes never repeat for the same player, that points always sum to
`3 × matches + draws`, and that standings are a total order given the seed.

---

## 8. Cost model (target: £0/month)

- Vercel Hobby: static/ISR for everything but room routes; card JSON in the
  bundle; no Image Optimization (Riot's CDN resizes for free); no cron; no edge
  middleware. A draft is a few hundred KB of HTML/JS and a few dozen function
  invocations.
- Supabase free: ~2 KB per room, websocket fan-out, weekly GitHub Action ping to
  prevent the 7-day pause.
- GitHub Actions free tier: monthly card-data refresh PR + the keepalive ping.
- Total: £0 unless the thing gets popular, at which point the first paid step is
  Supabase Pro (~$25/mo) — and the polling fallback delays even that.

---

## 9. Risks / decisions to watch

1. **Riot endpoint drift.** It's undocumented. Mitigations: data is committed, so
   a break never takes the site down; the `_next/data` scraper is a second path;
   the fetch script asserts card counts per set and fails loudly.
2. **Unpublished exact pack odds.** Community numbers only. Everything lives in
   `PACK_CONFIG` and can be retuned in one commit; the README states the
   assumptions.
3. **Rarity data is incomplete for UNL/VEN showcase variants** (the gallery lists
   none yet). Irrelevant while `showcaseUpgradeChance = 0`.
4. **IP**: card names, text, and art are Riot's. Unofficial fan project, clear
   disclaimer, no monetisation, art hotlinked rather than rehosted (also means we
   never serve their assets). If hotlinking is ever blocked, self-host a resized
   webp set (~1188 × 17 KB ≈ 20 MB) in `public/` or R2.
5. **8 humans is hard to assemble.** Hence bots-fill-seats and a pick timer are
   milestone-1/4 features, not stretch goals.
6. **No anti-cheat.** Packs are client-derivable by design. Stated in the README.
7. **Deck-code format churn.** The code format is already at v5 and the library's
   set table lists `ARC` and `RAD`, which don't appear in the public card gallery —
   so either upcoming or non-booster products. Pin the library version, keep the
   text and TTS exporters as format-independent fallbacks, and check whether
   ARC/RAD are boosterated before they'd ever be offered as draftable sets.
8. **Score reporting is trust-based.** Two-sided confirmation plus host override is
   the ceiling for a no-accounts app; don't over-engineer it.
9. **Match points, round counts and byes are our conventions**, not Riftbound
   rules (which only specify the tiebreaker order and power pairing). Keep them in
   a visible `EVENT_CONFIG` and say so in the UI so a TO isn't surprised.

---

## 10. Decisions made (2026-08-05)

1. **Realtime backend: Supabase free tier.** Postgres + Realtime websockets, with
   a weekly GitHub Action ping to prevent the 7-day idle pause. `store.ts` still
   stays an adapter so the Upstash+polling fallback remains a one-file swap.
2. **Build order: solo-vs-bots first** (milestones 0–3), rooms after. The engine
   and both screens ship with no backend, then multiplayer lands in milestone 4.
3. **Set pool default:** all four draftable sets selectable (OGN, SFD, UNL, VEN),
   with the newest — **VEN** — preselected as a single-set draft. The creator adds
   further sets and weights, and the seat×round preview updates live.
4. **Tournament:** Swiss, **best-of-one**, entered automatically once every player
   has submitted a decklist from the deck builder, with two-sided score reporting
   and host override. Official §409.2 tiebreakers; 3/1/0 points and
   `ceil(log2(players))` rounds as overridable defaults.
5. **Export:** Piltover Archive deck code is the primary target (it's what the
   Companion app and Piltover Archive itself import), with TTS, plain text and an
   internal permalink alongside. No Pixelborn exporter — it's shut down.
6. **Testing is architectural, not a phase.** Pure engine, injected time and
   randomness (ESLint-enforced), property-based invariants, golden fixtures keyed
   to an `engineVersion`, in-memory store for integration tests, Playwright for
   two happy paths. Coverage gate on `src/lib/**` only. See §5.
7. **Public repo from commit one**, so: no secrets in code ever, `.env.example`
   with key names only, zod-validated split `serverEnv`/`clientEnv`, RLS on every
   Supabase table with all writes via Route Handlers, GitHub push protection on,
   husky pre-commit secret scan. See §6.

### Still open

- **Licence.** Nothing chosen yet. MIT is the obvious default for a fan tool
  (permissive, familiar); AGPL if you'd rather nobody runs a closed fork. Note
  that whichever you pick covers *our code only* — Riot's card data, text and art
  are not ours to license, which the README states.
