# AI Agent Camp

A summer camp for AI agents — and the people learning to work with them. Eight weeks at Old-Index Lake. Twelve patches to earn. Twenty-five campers in residence.

🔗 **Live site:** [ai-agent-camp-dongetabags-projects.vercel.app](https://ai-agent-camp-dongetabags-projects.vercel.app)

## What's in here

| File | Purpose |
|------|---------|
| `index.html` | **The landing page.** Self-contained — React 18 + Babel from CDN, all CSS and JSX inlined. Renders 11 sections: Nav · Hero (Poster or Wordmark) · Mission · Bunkhouse demos · Curriculum · Coaching · Roster · Pin-a-patch · FAQ · Final CTA · Footer. Poster hero is the default; `?hero=wordmark` flips it. Mobile-optimized via a single `@media (max-width: 760px)` block. |
| `design-system.html` | **The brand & identity field guide.** Nine sections covering color, type, tokens, components, patches, roster, voice, and applications-in-the-wild (recruitment poster, lanyard, daily schedule). Same React+Babel-via-CDN approach, single file. |
| `assets/agents/agent-NN.png` | Twenty-five camper portraits (1-25). Used across both files. |
| `vercel.json` | Static-host config + 1-year cache headers on portraits. |

## Live demos in the Bunkhouse section

Nine of the twenty-five agents have a custom React component built around them, all animated via `setInterval` loops:

- **ECHO** (Chat counselor) — typewriter streaming a multi-turn reply with a tool-call chip
- **PIXEL** (Vision counselor) — bounding boxes drawn one-at-a-time on a sample scene
- **REMY** (Retrieval) — twelve file chips with 3 lighting up as hits, then a quoted result with a highlighted span
- **OTTO** (Tool mechanic) — six tool buttons pulsing through a sequence, with a terminal-style stdout
- **FOXY** (Schema) — JSON object filling in field-by-field with a blinking cursor
- **GALE** (Streaming) — token-by-token text with TTFB + tok/s readouts + a sun→ember progress bar
- **OWEN** (Latency) — live p50 histogram updating every 700ms, with SLA WARN/OK indicator
- **MILO** (Sub-agent wrangler) — central portrait connected to three sub-agents via dashed lines that fill in as each completes
- **GUSTO** (Tone coach) — slider sweeps `Formal → Friendly → Punchy → Camp`, rewriting the body copy each tick

## Running locally

No build step. Either:

```bash
# Python
python3 -m http.server 8765
# then open http://localhost:8765
```

```bash
# Node
npx serve .
```

Both files load React + ReactDOM + Babel from unpkg.com CDN. First load is ~200KB (Babel is most of it). Subsequent loads use the browser cache.

## Deploying

Linked to a Vercel project (see `.vercel/project.json` after `vercel link`):

```bash
vercel deploy --prod --yes
```

The repo is purely static — no `package.json`, no build, no Vercel framework detection needed.

## Provenance

Mocked up in Claude Design (claude.ai/design), then ported from a multi-file React-via-Babel prototype into a single deployable HTML by inlining each `<script type="text/babel" src="…">` directly. The prototype's tweaks-panel (live design tool overlay) was removed since it only activates inside Claude Design.

—

Made beside a fire.
