# Architecture

**Analysis Date:** 2026-03-04

## Pattern Overview

**Overall:** Next.js App Router with component-driven architecture and content-as-code documentation.

**Key Characteristics:**
- Server components for data fetching and documentation rendering
- Client components for interactive UI and state management
- Terminal/cyberpunk aesthetic applied as wrapper layer over base UI components
- MDX-based documentation system with fumadocs integration
- Registry pattern for distributing UI components as installable packages

## Layers

**Presentation Layer (UI Components):**
- Purpose: Reusable, styled UI building blocks
- Location: `components/ui/` (base components), `components/ui/cypher/` (themed variants)
- Contains: Button, Card, Dialog, Form inputs, Tables, Charts, and specialized gaming/terminal components
- Depends on: Radix UI primitives, Tailwind CSS, class-variance-authority for variants
- Used by: Page components, examples, blocks

**Application Pages Layer:**
- Purpose: Route handlers and page components that compose features
- Location: `app/` (Next.js App Router structure)
- Contains: Page components (`.tsx`), API routes (`.ts`), layouts, and dynamic routes
- Depends on: Components, lib utilities, documentation sources
- Used by: Next.js router, end users accessing URLs

**Theming & Styling Layer:**
- Purpose: Terminal/cyberpunk aesthetic application and theme management
- Location: `lib/themes.ts`, `components/theme-provider.tsx`, `components/active-theme.tsx`, `components/ui/cypher/styles/cyberpunk.css`
- Contains: Theme definitions, CSS variables, the "CypherCN" font styling
- Depends on: next-themes, Tailwind CSS custom properties
- Used by: All components via className application

**Documentation & Content Layer:**
- Purpose: MDX-based documentation and component showcase
- Location: `content/docs/` (markdown/MDX files), `app/docs/[[...slug]]/page.tsx` (renderer)
- Contains: Component documentation, block examples, guides
- Depends on: fumadocs-core, fumadocs-ui, fumadocs-mdx
- Used by: Docs pages, search indexing

**Registry & Distribution Layer:**
- Purpose: Package distribution system for component installation
- Location: `registry.json` (root), `lib/package.ts` (package loader), `app/r/[component]/route.ts` (API endpoint)
- Contains: Component metadata, file paths, installation instructions
- Depends on: Node.js filesystem, shadcn registry schema
- Used by: External tools (shadcn/ui or similar installers), developers copying components

**Utility & Configuration Layer:**
- Purpose: Shared helpers, constants, and type definitions
- Location: `lib/` (utilities), `config/` (navigation/site config), `types/` (TypeScript definitions), `hooks/` (React hooks)
- Contains: Class merging (`cn`), metadata generation, navigation structure, theme constants
- Depends on: clsx, tailwind-merge, Next.js types
- Used by: All layers

## Data Flow

**Component Discovery & Rendering:**

1. User navigates to `/docs/components/button`
2. Next.js matches route to `app/docs/[[...slug]]/page.tsx`
3. `generateStaticParams()` uses `source.generateParams()` to create static routes from MDX files in `content/docs/`
4. `generateMetadata()` fetches page from `source.getPage(slug)` to build SEO metadata
5. MDX content is rendered with components defined in `mdx-components.tsx`
6. Interactive examples from `components/examples/` are embedded in the documentation

**Registry Download Flow:**

1. External tool requests `/r/button.json`
2. `app/r/[component]/route.ts` validates `.json` suffix
3. Calls `getPackage(packageName)` from `lib/package.ts`
4. Reads `registry.json` to find package metadata
5. Loads actual file contents from disk for each file in the package
6. Returns complete package with code as JSON response
7. Analytics tracked via `@vercel/analytics/server`

**Theme Application Flow:**

1. Root layout wraps children with `ThemeProvider` (next-themes)
2. `ActiveThemeProvider` manages current active theme state
3. Components use `cn()` to merge base styles with theme-specific classes
4. Cypher-themed components (`components/ui/cypher/*`) wrap base components and add terminal styling
5. `lib/themes.ts` exports theme definitions used by theme selector
6. CSS variables apply theme colors to entire document

**State Management:**

- Server state: MDX content, registry data (SSG/SSR)
- Client state: Theme selection (persisted via localStorage via next-themes), UI interactions (modals, drawers, dropdowns)
- URL state: Search queries, component filters (via nuqs - Next.js URL search params)
- Analytics state: Tracked via @vercel/analytics and @wandry/analytics-sdk

## Key Abstractions

**Component Variant Pattern:**

- Purpose: Support multiple visual styles of the same component
- Examples: `components/ui/cypher/button.tsx`, `components/ui/cypher/card.tsx`
- Pattern: Base component from `components/ui/` wrapped in a Cypher variant that applies terminal aesthetic via CVA variants and custom styling

**Cypher Styling Pattern:**

- Purpose: Create "terminal" aesthetic variants of UI components
- Examples: Button with `[text]` bracket wrapping, glow effects, rounded-none corners, monospace fonts
- Pattern: Import base component, apply `cyphercn` class for font, add CSS custom properties for glow effects via `cyberpunk.css`

**Block Components:**

- Purpose: Pre-built page layouts for specific use cases (gaming, dashboards, authentication)
- Examples: `components/ui/cypher/blocks/main-menu.tsx`, `components/ui/cypher/blocks/character-sheet.tsx`
- Pattern: Composed from multiple UI components, self-contained units documenting in `content/docs/blocks/`

**MDX Integration Pattern:**

- Purpose: Embed interactive components directly in documentation
- Examples: Component previews in `/docs/components/*` pages
- Pattern: Define custom MDX components in `mdx-components.tsx`, use them in `.mdx` files with `<ComponentPreview />` and code blocks

## Entry Points

**Web Application:**
- Location: `app/layout.tsx` (root) → `app/page.tsx` (home)
- Triggers: Browser navigation to `/`
- Responsibilities: Root layout with providers, theme setup, header/footer, sidebar management; home page with showcase and project submission CTA

**Documentation Pages:**
- Location: `app/docs/[[...slug]]/page.tsx`
- Triggers: Navigation to `/docs/**` routes
- Responsibilities: Render MDX content, generate metadata, show navigation breadcrumbs, display copy buttons, generate static params

**Registry API:**
- Location: `app/r/[component]/route.ts`
- Triggers: HTTP GET to `/r/{component}.json`
- Responsibilities: Validate request, load component metadata and files, return JSON, track analytics

**Search API:**
- Location: `app/api/search/route.ts`
- Triggers: Search queries from documentation
- Responsibilities: Index MDX content using Orama, return search results

**Component Showcase:**
- Location: `app/page.tsx` (embedded), `components/examples/component-showcase.tsx`
- Triggers: Home page load, dashboard access
- Responsibilities: Display interactive examples of UI components, allow theme switching

## Error Handling

**Strategy:** Graceful fallbacks with user-friendly error states.

**Patterns:**
- 404 handling: `app/not-found.tsx` for unmapped routes; `notFound()` for missing docs
- API errors: Try-catch blocks with console.error logging (e.g., in `app/r/[component]/route.ts`)
- Validation: Zod schemas for component names and route parameters
- Analytics: Errors caught but don't break page rendering (`await track()` wrapped in try-catch)

## Cross-Cutting Concerns

**Logging:** Minimal - uses console.error for API failures and development issues. Production analytics via @vercel/analytics and @wandry/analytics-sdk.

**Validation:** Zod for runtime validation of component names, route params, and form inputs (e.g., `submit-project-form.tsx`).

**Authentication:** Not implemented - site is public. User state managed only for theme selection.

**Performance:**
- Static site generation (SSG) via `generateStaticParams()` for docs
- Server components by default for faster initial loads
- Component caching enabled in next.config (`cacheComponents: true`)
- Image optimization via Next.js Image component
- Markdown processed at build time via fumadocs-mdx

---

*Architecture analysis: 2026-03-04*
