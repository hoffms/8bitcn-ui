# Technology Stack

**Analysis Date:** 2026-03-04

## Languages

**Primary:**
- TypeScript 5.9.3 - Core application language, all source files use `.ts` and `.tsx` extensions
- JSX/TSX 19.2 - React components with Next.js App Router

**Secondary:**
- JavaScript - Build scripts and configuration files (`.js`, `.mjs` files)

## Runtime

**Environment:**
- Node.js 24.3.0 (minimum version - see package.json)

**Package Manager:**
- pnpm 9.15.4 - Primary dependency manager with monorepo support
- Lockfile: `pnpm-lock.yaml` present

## Frameworks

**Core:**
- Next.js 16.1.4 - Full-stack React framework with App Router (`next.config.ts`)
  - Server Components enabled
  - MDX integration via `fumadocs-mdx`
  - File-based routing with dynamic segments

**UI & Components:**
- React 19.2.3 - Base component framework
- React DOM 19.2.3 - DOM rendering
- Radix UI 1.4.3 - Headless component primitives (15+ individual Radix packages)
- shadcn/ui integration - Via `components.json` with custom `@cyphercn` registry

**State & Forms:**
- React Hook Form 7.71.2 - Form state management
- TanStack React Form 1.27.7 - Alternative form handling
- Zod 4.3.5 - TypeScript-first schema validation
- @hookform/resolvers 5.2.2 - Bridge for form validation

**Data & Tables:**
- TanStack React Table 8.21.3 - Headless table component
- Drizzle ORM 0.45.1 - Type-safe database ORM for TypeScript
- Drizzle Kit 0.31.8 - Drizzle migrations and schema tooling
- @neondatabase/serverless 1.0.2 - Serverless PostgreSQL client

**Styling:**
- Tailwind CSS 4.1.18 - Utility-first CSS framework
- @tailwindcss/postcss 4.1.18 - PostCSS plugin for Tailwind v4
- PostCSS 4 (implicit) - CSS transformation via `postcss.config.mjs`
- class-variance-authority 0.7.1 - Component variant management
- clsx 2.1.1 - Conditional className utilities
- tailwind-merge 3.4.0 - Merge Tailwind classes intelligently

**UI Utilities & Interactions:**
- Lucide React 0.562.0 - Icon library
- Tabler Icons React 3.36.1 - Alternative icon set
- Sonner 2.0.7 - Toast notifications
- Embla Carousel React 8.6.0 - Carousel/slider component
- React Resizable Panels 4.6.5 - Draggable panel layouts
- @dnd-kit core + utilities + sortable + modifiers - Drag-and-drop functionality (v6.3.1+)
- Input OTP 1.4.2 - One-time password input
- React Day Picker 9.13.2 - Date picker component
- date-fns 4.1.0 - Date utility library

**Documentation & Content:**
- Fumadocs 16.4.7 (core, MDX, UI) - Documentation framework
- MDX 2.0+ - Markdown with embedded React components
- front-matter 4.0.2 - YAML frontmatter parsing
- shiki 3.21.0 - Syntax highlighting
- react-shiki 0.9.1 - Shiki integration for React
- html-to-image 1.11.13 - HTML to image conversion (profile creator)
- html2canvas 1.4.1 - Canvas-based HTML rendering

**Search:**
- Fumadocs Core - Built-in full-text search via Orama (language: "english")

**Other Components:**
- three 0.182.0 - 3D graphics library (threejs)
- Recharts 2.15.4 - Chart/graph library
- Base UI React 1.2.0 - Advanced UI components
- @origin-space/image-cropper 0.1.9 - Image cropping utility
- Vaul 1.1.2 - Drawer/modal component
- cmdk 1.1.1 - Command menu/palette

**Theme & Appearance:**
- next-themes 0.4.6 - Theme management for Next.js
- Nuqs 2.8.6 - URL state management

## Testing & Quality

**Linting & Formatting:**
- Biome 2.4.0 - Fast JavaScript/TypeScript linter and formatter
- Ultracite 7.2.3 - Zero-config preset for Biome (extends core, next, react presets)
- Husky 9.1.7 - Git hooks manager
- lint-staged 16.2.7 - Pre-commit linting

**Build Tools:**
- shadcn 3.8.1 - UI component CLI for adding components

## Key Dependencies

**Critical:**
- `drizzle-orm` 0.45.1 - All database interactions flow through this ORM
- `@neondatabase/serverless` 1.0.2 - Database connection, required for `DATABASE_URL`
- `fumadocs-core` + `fumadocs-mdx` - Documentation generation and search infrastructure
- `next` 16.1.4 - All routing, API routes, server-side rendering

**Infrastructure:**
- `react-hook-form` 7.71.2 - Form state in profile-creator, character-sheet, submit-project pages
- `zod` 4.3.5 - Runtime type validation across form submissions
- `recharts` 2.15.4 - Dashboard visualization component
- `@vercel/analytics` 1.6.1 - Server-side event tracking on registry downloads
- `@vercel/speed-insights` 1.3.1 - Web vitals monitoring

## Configuration

**Environment:**
- Next.js environment detection: `process.env.NODE_ENV` (development/production)
- Development indicator: `process.env.APP_ENV === "development"` (controls screen size debug component)
- All environment variables defined in `.env.local` or deployment platform

**Build:**
- `next.config.ts` - Next.js configuration with MDX support
- `tsconfig.json` - TypeScript compiler options (target: ES2017, strict mode enabled)
- `biome.jsonc` - Biome linter/formatter configuration extending Ultracite presets
- `tailwind.config.*` - Implicit Tailwind configuration via @tailwindcss/postcss
- `postcss.config.mjs` - PostCSS configuration for Tailwind
- `components.json` - shadcn/ui configuration with `@cyphercn` registry at `https://cyphercn.com/r/{name}.json`

**Database:**
- `drizzle.config.ts` - Drizzle ORM schema and migration configuration
- Dialect: PostgreSQL
- Schema location: `db/schema.ts`
- Migrations location: `db/migrations/`

## Platform Requirements

**Development:**
- Node.js 24.3.0+ (specified in package.json)
- pnpm 9.15.4+ (as specified in packageManager field)
- TypeScript 5.9.3 (installed as devDependency)
- Git (for Husky hooks)

**Production:**
- Deployment target: Vercel (indicated by @vercel packages)
- PostgreSQL database via Neon (serverless PostgreSQL with @neondatabase/serverless)
- Environment variables required: `DATABASE_URL`, `GITHUB_TOKEN`, `NEXT_PUBLIC_WANDRY_ANALYTICS_TOKEN`, `APP_ENV`

---

*Stack analysis: 2026-03-04*
