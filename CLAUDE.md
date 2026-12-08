# whimsicalcoda — project guide

hanst's portfolio site, which also runs their freelance web-dev business.
Extends the global `~/.claude/CLAUDE.md`. The README is for visitors; this file
holds what a new session needs to pick the work up. Private notes (targets,
budget, accounts) are in `CLAUDE.local.md`, which stays out of the repo.

## What it is

- **Public side:** shows clients what hanst builds and takes quote requests.
- **Private side (later):** an admin page only hanst can log into, for tracking
  leads (new → talking → won → done), projects, deposits and balances.
- **Clients:** overseas first, plus local PH businesses that have no website.

## Decisions (don't re-ask)

- Brand: **whimsicalcoda**. GitHub: `JaiLeonor/portfolio`, public (hanst,
  2026-12-07). Anything private (income targets, budget, accounts, client
  details) goes in `CLAUDE.local.md`, never in a tracked file or a commit
  message.
- Stack: **MERN, JavaScript** (not TypeScript).
- Hosting: free tiers only. Cloudflare Pages for the React site,
  `*.pages.dev` until a domain is bought. Where the Express API runs is decided
  when the API gets built. MongoDB Atlas free cluster, Resend for lead emails.
  Check current free-tier terms before relying on them.
- **Concept sites stand in for client work**: Kapé Tala (café), Bantay Vet
  (vet clinic), Bahay & Co. (real estate, Cavite). They are made-up businesses with sample content, always labelled
  "concept". Never present them as real clients, and never invent
  testimonials, reviews or client logos.
- Build order: public portfolio (with quote form) → concept sites, each with a
  case study → private admin.
- Homepage direction: **option 4, Dark room** (2026-11-23). Brief:
  `.taste-skill/dark-room/` (direction sheet + `copy.md`, local only).
- Each concept site gets its own GitHub repo and Vercel project. On the
  portfolio, a sample is a card → case study page → "View live site" button.
- Prices (middle tier, PHP with approx. USD at ₱58/$1): one-page ₱12,000,
  small business site ₱25,000, booking or listings ₱40,000, care plan
  ₱2,500/month.
- Payment and care plan terms (hanst, 2026-12-07): half to start, half at
  launch; the ₱40,000 site can be paid in three parts (40% / 30% at the draft /
  30% at launch). Domain renewal (about ₱800/year) paid by the client at cost.
  Care plan: up to an hour of changes a month, unused hours expire, bigger work
  quoted per job, replies within one working day; a client who stops it keeps
  the site and gets the code, hosting and domain. All in `src/data/site.js`.
- The FAQ says openly that sites are built with AI coding tools, mainly Claude
  (hanst, 2026-12-07), as its 7th answer.
- About uses hanst's real name and a real photo; contact uses a new
  studio email. Both are placeholders until hanst supplies them.
- No sideways scrolling anywhere, so the hero strip is still (no drag row).
- Rollup runs as `@rollup/wasm-node` (npm override) because Windows Smart App
  Control blocks its native binary on this machine.
- Every site hanst ships (concept and client) is built with React (hanst,
  2026-12-06). Client and concept sites: **Astro 7 + React 19, JavaScript,
  static output** (hanst picked it over Next.js, 2026-12-06), so pages arrive
  as finished HTML for Google and Messenger link previews, and only
  interactive parts run React (`client:*` islands). Anything that depends on
  the clock is worked out after load, never at build time.
- Hosting for paid client work can't be Vercel Hobby (its terms limit it to
  personal, non-commercial use). Cloudflare Pages' free plan allows business
  sites; client sites and the concept sites move there, and so does the
  portfolio itself (hanst, 2026-12-07). Its link-preview tags use
  `https://whimsicalcoda.pages.dev` unless `SITE_URL` is set when building
  (`vite.config.js`); case study pages share the homepage's preview because
  the portfolio renders in the browser.
- The three concept sites each live in their own **public** repo next to this
  one: `C:\Users\hanst\Projects\kape-tala` (JaiLeonor/kape-tala), `bantay-vet`,
  `bahay-co`. Rebuilt in Astro + React on branch `chore/astro-react-rebuild`
  in each repo (2026-12-06, uncommitted). The live copies are still the old
  plain-HTML builds on Vercel team **whimsicalcoda** (personal Hobby team):
  https://kape-tala.vercel.app, https://bantay-vet.vercel.app,
  https://bahay-co.vercel.app (deploy: `npx --yes vercel@68.6.0 deploy --prod
  --yes --scope whimsicalcoda`; always name the scope). Accounts: GitHub
  JaiLeonor, that Vercel team and a Cloudflare account.

## Current status

- 2026-12-06: public site built on branch `feat/dark-room-homepage`: Vite +
  React homepage, three case study pages, quote page (opens an email until the
  Express API exists), photo credits, 404. Concept sites are React components
  in `src/components/Concept.jsx`, which also power the "try it" box. Not
  tested yet (feature first). How to run and drive it:
  `docs/feature-map/public-site.md`.
- 2026-12-06: the three concept sites were built, pushed to their own public
  repos and deployed (addresses above); the portfolio's case studies link to
  them. The portfolio itself is not deployed yet (waiting on the studio email
  and hanst's photo).

## Working rules for this repo

- Design work follows the `design-taste-frontend` skill run (direction sheet,
  inspector, screenshots at 1440/768/390) plus hanst's
  `~/.claude/design-preferences.md`.
  - Headless Chrome won't render narrower than about 500px. Shoot phone views
    through `.taste-skill/options/frame.html` (a 390px iframe).
- Photos: fetch them with the skill's `assets.mjs --get … --to public/img`,
  which records each one's credit in `public/img/credits.json`; then add it
  to `credits` in `src/data/site.js` so it shows on `/credits`.
- Tests: Jest + supertest for the Express API, Cypress for the UI. Feature
  first; run the tests only once hanst says the feature is done.
