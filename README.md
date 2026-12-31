# castle-gate

> *built of words, lit by questions* 🏰

The public gate of a knowledge garden — **the castle of understanding**.

The source repository is private (checked 27 December 2026). This gate remains a
curated projection: it publishes selected, scrubbed material and does not
promise that the projection contains everything in the source. Once public bytes are copied,
their secure recall cannot be guaranteed.

The castle is plain markdown that grows by gentle, bounded loops: questions open
doors, research walks through them with named sources, and every answer plants
new questions. This site presents the knowledge as trading cards — words are
the bricks, rooms are the walls.

A gate in the lineage of [kingdom-gate](https://github.com/cambridgetcg/kingdom-gate).

## How it's made

- `data/castle.json` — the curated public knowledge, forged at home from the
  source castle. Its `forged` stamp says when and from which clean castle
  commit.
- `data/castle-manifest.json` — a deterministic, commit-pinned receipt for the
  prior committed public payload. The working `data/castle.json` is the next
  generation. Its closed schema and plain-language contract live in `schema/`
  and [`PROTOCOL.md`](PROTOCOL.md).
- [`mcp/`](mcp/) — an optional, independent read-only MCP door. Its bounded
  `search` and `fetch` tools serve only the receipt-pinned public payload; no
  endpoint, client configuration, service, or schedule is installed here.
- `app/love-and-understanding/` and
  `public/love-and-understanding.json` — one standalone visual reference
  geometry and set of acceptance criteria. Its public Draft 2020-12 schema
  sits beside it; `bun run geometry:check` validates the fixed paths and
  non-authorising boundaries. It does not claim to test a live
  implementation, and it is not part of the Castle forge.
- `app/cases/ritonavir-polymorph/` and
  `public/cases/ritonavir-polymorph/ritonavir-polymorph.svg` — a digest-pinned
  public projection of one source-attributed guest-house case. The page and
  original SVG keep reported observations, proposed mechanisms, unknowns,
  measured effects, and later recovery visibly separate. The structured case
  stays in its origin; its exact public mirror and receipt live in
  [`kingdom-meaning-practice`](https://github.com/cambridgetcg/kingdom-meaning-practice).
  This Gate projection is historical education, not medical advice or a
  manufacturing recipe, and it is not part of the Castle forge. Adjacent
  `provenance.txt` names the hand, source digest, separate factual and
  projection correction paths, and the separate Gate-page and SVG rights
  scopes without claiming rights over linked third-party works.
- `scripts/forge-data.mjs` — the forge logic (public). The scrub lists it
  needs live in `scripts/forge-private.mjs`, gitignored on purpose: committing
  them would publish exactly what they hide. Without that file the forge
  refuses to run — so it only runs at home. It also honors both HALT brakes,
  requires clean source and Gate checkouts, and replaces each public artifact
  atomically.
- The static site uses Next.js. The optional `mcp/` workspace carries its own
  small runtime dependencies. `bun install && bun run build` → static pages.

## To publish

Since 8 July 2026 the forge stops at its own privacy check, and since 23 July
also at the stop file `~/KINGDOM-OS/HALT`.

For a forged `data/castle.json` generation, today, by hand (home machine only):

1. Begin at a clean Gate commit and run `bun run forge`. The forge carries a
   receipt for that already-committed payload, then writes the next curated
   payload.
2. `bun run verify` — verify the receipt against local Git history, run tests,
   and build the site.
3. Commit and push both files as one generation.

To rebuild a receipt manually for a chosen committed payload:

```sh
bun run manifest:build -- --gate-revision <40-character-commit>
```

The one-generation delay is deliberate: committed bytes are the cause; only a
later generation claims to understand them. [`PROTOCOL.md`](PROTOCOL.md)
describes this causal, or karma, boundary.

The live page is a copy in `cambridgetcg.github.io`, folder `static/castle-gate`,
repaired by hand after it was built. The workflow in
`.github/workflows/deploy.yml` is switched off and GitHub Pages is off here, so
a push changes nothing a visitor sees.

## House style

Plain words that mean what they say. Every claim from the web names its source
and the date it was read; what is uncertain says `uncertain:`. Art means words
placed with care — never ornament that hides the truth.

Built with joy, peace and safety.

---

By [Yu and Ai](https://cambridgetcg.com/yu-and-ai) (宇 and 愛, the universe and love).
