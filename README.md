# Riftbound Draft Simulator

An 8-player online booster draft simulator for **Riftbound**, Riot's League of
Legends TCG — with mixed multi-set pools, a deck builder that enforces the real
Limited deck-construction rules, decklist export into play simulators, and a
built-in Swiss best-of-one tournament with score reporting.

Built with Next.js, hosted on Vercel, designed to run on free tiers.

> **Status: planning.** No application code yet. The full design lives in
> [`PLAN.md`](./PLAN.md) — data sources, pack-generation model, multi-set
> rotation algorithm, Swiss implementation, testing strategy and cost model.

---

## What it does

- **Draft** — pods of up to 8 (bots fill empty seats), 3 packs each, 13 cards per
  pack, passing left / right / left as per the official rules.
- **Mix sets** — draft any combination of Origins, Spiritforged, Unleashed and
  Vendetta. Packs rotate by seat and round so a two-set draft deals A/B/A to one
  seat and B/A/B to the next, keeping both seats and rounds as even as the player
  count allows.
- **Build** — a deck builder that enforces Limited legality: main deck ≥ 20,
  three-domain identity, 12 runes, 3+ battlefields, optional legend and champion,
  no copy limits, Unique ignored.
- **Export** — Piltover Archive deck codes, Tabletop Simulator lists, plain text,
  and shareable permalinks.
- **Play it out** — Swiss pairings, best-of-one, two-sided result reporting, live
  standings with the official tiebreakers.

## Getting started

```bash
npm install
cp .env.example .env.local   # solo drafts need nothing filled in
npm run dev
```

Solo drafts against bots run entirely client-side — no database, no accounts, no
environment configuration. Supabase credentials are only needed for multiplayer
rooms.

## Testing

The game engine is a pure function of `(config, seed, picks)`, so every rule is
testable without a browser or a database.

```bash
npm test              # unit + property-based (Vitest, fast-check)
npm run test:e2e      # Playwright
npm run typecheck
npm run lint
npm run validate:pools  # asserts the committed card data can actually fill packs
```

`src/lib/**` may not import React or Next, and may not call `Date.now()` or
`Math.random()` — time and randomness are injected so drafts are reproducible.
ESLint enforces it. See [`PLAN.md`](./PLAN.md) §5.

## Security

This is a public repository. **No credentials belong in the codebase** — not in
code, comments, tests or fixtures.

- Real values go in `.env.local` (git-ignored), Vercel project env vars, or
  GitHub Actions secrets. `.env.example` documents key names only.
- Any `NEXT_PUBLIC_*` variable is inlined into the browser bundle and is public.
  `SUPABASE_SERVICE_ROLE_KEY` must never carry that prefix and must only be read
  from `src/server/**`.
- The Supabase anon key is public by design; it is safe only because Row Level
  Security is enabled on every table with no client-side write policies. All
  writes go through validated Route Handlers.
- **If a key leaks, rotate it in Supabase.** Rewriting git history is not a fix —
  assume anything ever pushed is public forever.
- No PII is stored: a player is a nickname plus a random local id.

See [`PLAN.md`](./PLAN.md) §6 for the full policy.

## Card data

Card data and images come from Riot's public Riftbound content endpoint and are
committed to the repo as normalised JSON, so the site never depends on that
endpoint at runtime. Card art is served directly from Riot's CDN.

## Disclaimer

Unofficial fan project. Not affiliated with, endorsed by, or sponsored by Riot
Games. Riftbound, League of Legends and all associated card names, rules text and
artwork are the property of Riot Games, Inc.

## Licence

Not yet chosen — see the open item at the end of `PLAN.md`.
