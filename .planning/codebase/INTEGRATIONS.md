# External Integrations

**Analysis Date:** 2026-03-04

## APIs & External Services

**GitHub API:**
- GitHub Contributor API - Used to fetch contributors list for `/contributors` page
  - Endpoint: `https://api.github.com/repos/jubscodes/cyphercn-ui/contributors`
  - Implementation: `app/contributors/page.tsx` (lines 39-46)
  - Auth: Optional via `GITHUB_TOKEN` environment variable
  - Purpose: Display contributor avatars, names, and contribution counts
  - Repo: `jubscodes/cyphercn-ui`

**GitHub GraphQL/REST (RSS Feed):**
- Used in `/rss.xml/route.ts` for retrieving last commit date for components
  - SDK: `@wandry/analytics-sdk` provides GitHub integration
  - Auth: `process.env.GITHUB_TOKEN` required (environment variable)
  - Purpose: Populate RSS feed with accurate publication dates based on last edit

## Data Storage

**Databases:**
- PostgreSQL (Neon Serverless)
  - Provider: Neon Database
  - Connection: `process.env.DATABASE_URL` (serverless connection string)
  - Client: `@neondatabase/serverless` via `neon()` function
  - ORM: Drizzle ORM `drizzle-orm/neon-http`
  - Schema location: `db/schema.ts`
  - Connection setup: `db/drizzle.ts` (lines 1-11)
  - Tables defined:
    - `projects` - Stores project submissions from `/submit-project` page
      - Fields: `id` (UUID), `name`, `url` (unique), `createdAt`, `updatedAt`
  - Migration tool: Drizzle Kit with migrations in `db/migrations/`

**File Storage:**
- Local filesystem only for static assets
  - Public assets: `public/` directory
  - Documentation content: `content/docs/` directory (MDX files)
  - Component registry: `registry.json` in project root

**Caching:**
- Next.js built-in caching
  - RSS feed: 3600s (1 hour) with stale-while-revalidate for 86400s (24 hours)
  - Cache-Control headers set in `app/rss.xml/route.ts` (lines 62-66)

## Authentication & Identity

**Auth Provider:**
- No centralized auth system (custom/minimal)
- GitHub OAuth implied for future integrations (due to GITHUB_TOKEN requirement)
- Anonymous access for most features
- No login flows implemented (routes exist but are stubs: `app/login/page.tsx`, `app/login-with-image/page.tsx`)

## Monitoring & Observability

**Error Tracking:**
- Sentry: Not detected
- Custom error logging: Only via `console.error()` in API routes

**Logs:**
- Console logging only
  - Examples in `app/rss.xml/route.ts` (line 23 - warning for missing categories)
  - Examples in `app/r/[component]/route.ts` (line 28 - error handling)
  - Examples in `app/r/registry.json/route.ts` (line 14 - error handling)

**Analytics:**
- Vercel Analytics (Production only)
  - SDK: `@vercel/analytics/react` and `@vercel/analytics/server`
  - Integration points:
    - `app/layout.tsx` (line 65) - Client-side Analytics component
    - `app/r/registry.json/route.ts` (lines 10-12) - Tracks "Registry download" events
    - `app/r/[component]/route.ts` (lines 24-26) - Tracks individual component downloads
  - Conditional tracking: Only active in production (`process.env.NODE_ENV === "production"`)

**Performance Monitoring:**
- Vercel Speed Insights
  - SDK: `@vercel/speed-insights/next`
  - Integration: `app/layout.tsx` (line 66) - SpeedInsights component
  - Monitors Web Vitals automatically

**Wandry Analytics SDK:**
- Package: `@wandry/analytics-sdk` 1.16.0
- Integrations:
  - Registry event tracking: `proxy.ts` (lines 5-8)
    - Function: `captureRegistryEvent()` for all requests
    - Auth token: `process.env.NEXT_PUBLIC_WANDRY_ANALYTICS_TOKEN`
  - RSS feed generation: `app/rss.xml/route.ts` (line 2)
    - Function: `generateRegistryRssFeed()` with GitHub integration
- Purpose: Track component registry access and provide RSS feed functionality

## CI/CD & Deployment

**Hosting:**
- Vercel - Indicated by use of Vercel Analytics, Speed Insights, and Next.js 16+
- Target: Production environment via `process.env.NODE_ENV === "production"` checks

**CI Pipeline:**
- Git hooks via Husky
- Pre-commit linting via lint-staged
- Automated formatting via Biome/Ultracite
- No external CI service detected (e.g., GitHub Actions config not found)

**Build Process:**
- Next.js build: `next build`
- Development: `next dev` with hot reload
- Production: `next start`

## Environment Configuration

**Required env vars:**
- `DATABASE_URL` - PostgreSQL connection string (required, validated in `db/drizzle.ts` and `drizzle.config.ts`)
- `GITHUB_TOKEN` - GitHub API token for RSS feed generation and component metadata (required in `app/rss.xml/route.ts`)
- `NEXT_PUBLIC_WANDRY_ANALYTICS_TOKEN` - Public analytics token for Wandry SDK (optional, used in `proxy.ts`)
- `NODE_ENV` - Set by deployment platform (development/production)
- `APP_ENV` - Development indicator for showing debug screen (optional, checked in `app/layout.tsx`)

**Secrets location:**
- Environment variables: `.env.local`, `.env.production`, or deployment platform (e.g., Vercel dashboard)
- No `.env` file committed to git (per `.gitignore`)
- Secrets never exposed in client code (only `NEXT_PUBLIC_WANDRY_ANALYTICS_TOKEN` is public)

## Webhooks & Callbacks

**Incoming:**
- None detected

**Outgoing:**
- None detected currently
- Future capability: Wandry SDK may support webhooks for analytics

## Registry Integration

**Component Registry:**
- Registry location: `r/registry.json` endpoint served at `/r/registry.json`
- Format: shadcn/ui registry JSON schema (imported from `shadcn/schema`)
- Consumption: Via shadcn CLI: `pnpm dlx shadcn@latest add @cyphercn/{component}`
- Custom registry endpoint: `https://cyphercn.com/r/{name}.json` (configured in `components.json`)
- Individual component routes: `/r/{component}.json`
  - Served by `app/r/[component]/route.ts`
  - Includes static generation for all component names via `generateStaticParams()`

**Documentation Integration:**
- Framework: Fumadocs MDX
- Content source: `content/docs/` directory with MDX files
- Search: Full-text search via Fumadocs/Orama with English language support
- Search endpoint: `app/api/search/route.ts`
  - Uses `createFromSource()` from `fumadocs-core/search/server`

---

*Integration audit: 2026-03-04*
