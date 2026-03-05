# Coding Conventions

**Analysis Date:** 2026-03-04

## Overview

This project enforces strict code quality standards through **Ultracite**, a zero-config preset built on Biome. All formatting, linting, and code style rules are automated through the Ultracite configuration in `biome.jsonc`. Most issues are automatically fixable with `pnpm dlx ultracite fix`.

## Naming Patterns

**Files:**
- Components: `PascalCase` (e.g., `ThemeProvider.tsx`, `SubmitProjectForm.tsx`)
- Utilities and helpers: `camelCase` (e.g., `utils.ts`, `package.ts`, `metadata.ts`)
- Hooks: `useKebab` pattern (e.g., `use-mobile.ts`, `use-copy-to-clipboard.ts`)
- Server functions: `camelCase` (e.g., `projects.ts`)

**Functions and Variables:**
- Functions: `camelCase` for utilities (`cn`, `absoluteUrl`, `getPackage`), `PascalCase` for React components (`ThemeProvider`, `SubmitProjectForm`)
- Constants: `UPPER_SNAKE_CASE` (e.g., `MOBILE_BREAKPOINT`, `MIN_PROJECT_NAME_LENGTH`, `MAX_PROJECT_NAME_LENGTH`, `URL_PROTOCOL_REGEX`)
- Variables: `camelCase` (e.g., `isMobile`, `isSubmited`, `packageName`, `registryPath`)

**Types and Interfaces:**
- Type names: `PascalCase` with descriptive names (`RegistryParams`, `CyphercnButtonProps`, `VariantProps`)
- Type imports: `import type { Name }` syntax (e.g., in `theme-provider.tsx`: `import type * as React from "react"`)
- Extend components consistently: `React.ComponentProps<T>` pattern

**Component Props:**
- Spread rest props explicitly: `...props` (e.g., `Button` component accepts `React.ComponentProps<"button">`)
- Define inline intersection types for complex props (e.g., Button extending both `React.ComponentProps<"button">` and variant props)

## Code Style

**Formatting:**
- Tool: Biome (Ultracite preset)
- Config file: `/Users/jubs/Projects/cyphercn/biome.jsonc`
- Use `pnpm dlx ultracite fix` to auto-format code before committing
- Use `pnpm dlx ultracite check` to verify compliance

**Linting:**
- Tool: Biome with Ultracite presets
- Extends: `ultracite/core`, `ultracite/next`, `ultracite/react`, `ultracite/biome/*`
- Special overrides: Cypher UI components (`components/ui/cypher/**`) have relaxed rules for namespace imports and exported imports

**Line Length & Formatting:**
- No strict line length enforced by Biome, but readable line lengths are preferred
- Single-line properties acceptable for short values
- Multi-line JSX components standard (see `SubmitProjectForm` and component definitions)

## Import Organization

**Order:**
1. External libraries (React, Next.js, third-party packages)
2. Type imports from external libraries (`import type { ... } from "..."`)
3. Internal absolute imports from `@/` path alias
4. Type imports from internal modules (`import type { ... } from "@/..."`)
5. Relative imports (rare, typically avoided in favor of `@/`)

**Example from actual code (`/Users/jubs/Projects/cyphercn/components/forms/submit-project-form.tsx`):**
```typescript
import { useForm, useStore } from "@tanstack/react-form";
import { Loader2 } from "lucide-react";
import { useState } from "react";
import { toast } from "sonner";
import { z } from "zod";
import { SubmitSuccessCard } from "@/components/submit-success-card";
import { Button } from "@/components/ui/cypher/button";
import { createProject } from "@/server/projects";
```

**Path Aliases:**
- Base alias: `@/*` maps to project root (defined in `tsconfig.json`)
- Standard usage: `@/components`, `@/lib`, `@/server`, `@/db`
- Avoid barrel files (index files that re-export everything) per Ultracite guidelines

**Type Imports:**
- Always use `import type` for TypeScript types to enable tree-shaking
- Example: `import type * as React from "react"` in `theme-provider.tsx`

## Error Handling

**Patterns:**
- Throw `Error` objects with descriptive messages: `throw new Error("Description")`
- Examples from codebase:
  - `throw new Error("DATABASE_URL is not set")` in `db/drizzle.ts`
  - `throw new Error("Package not found in registry")` in `lib/package.ts`
  - `throw new Error("useSidebar must be used within a SidebarProvider.")` in hooks
  - `throw new Error("Failed to create project")` in `server/projects.ts` and forms
- Use `try-catch` blocks for async operations
- In async form handlers: wrap server actions in try-catch, handle errors meaningfully
- In API routes: use `NextResponse.json()` with appropriate status codes and error objects
- Example API pattern in `/Users/jubs/Projects/cyphercn/app/r/[component]/route.ts`:
  ```typescript
  try {
    const pkg = await getPackage(packageName);
    return NextResponse.json(pkg);
  } catch (error) {
    console.error(error);
    notFound();
  }
  ```
- Return error messages from server actions as strings (e.g., `return "Project already added."` in `createProject`)

**Logging:**
- Use `console.error()` for errors: `console.error(error)` for caught exceptions
- Use `console.warn()` for warnings: `console.warn('Item ${item.name} has no category')` in RSS generation
- Remove debugging statements before committing (no `console.log`, `debugger`, `alert`)
- Use toast notifications for user-facing errors: `toast.error(message)`, `toast.success(message)`

## Comments

**When to Comment:**
- Add comments only for complex business logic or non-obvious algorithmic decisions
- Prefer self-documenting code with clear naming
- Use JSDoc-style comments for context hooks and complex utilities (e.g., mobile breakpoint comment in `use-mobile.ts`)

**Examples:**
- Mobile hook includes inline comment: `/** Matches Tailwind's default `md` (768px). Keep in sync... */`
- Form schema constants extracted with clear names instead of magic numbers
- No excessive comments for straightforward imperative code

**TypeScript Suppressions:**
- Use `// @ts-expect-error` with justification when necessary (not preferred, but acceptable)
- Example in `lib/package.ts`: `// @ts-expect-error - RegistryItem["files"] is not typed correctly`

## Function Design

**Size:**
- Keep functions focused and reasonably short
- Extract complex logic into well-named helper functions or constants
- Example: Form schema defined separately from component in `submit-project-form.tsx`

**Parameters:**
- Prefer destructured parameters for component props
- Accept `React.ComponentProps<T>` for wrapper components
- Use typed object parameters for function arguments

**Return Values:**
- React components return JSX
- Server actions can return union types (success or error): `Promise<string | SelectProject>`
- Async API handlers return `NextResponse` objects
- Utilities return simple, predictable types

## Module Design

**Exports:**
- Named exports preferred for most code: `export function ComponentName() { ... }`
- Named exports for utilities: `export function cn() { ... }`
- Re-export from wrapper components: `export { Button, buttonVariants }`
- Use `export const` for configuration objects and constants
- Example from `metadata.ts`: `export const sharedMetaData = { ... }` and individual `export const X = "..."` for each metadata

**Barrel Files:**
- **Avoided in general code** per Ultracite performance guidelines
- Exception: Some component directories re-export UI primitives (e.g., button components)
- Keep re-exports minimal and intentional

**Component Composition:**
- Wrapper components use slot pattern: `asChild` prop with `Slot.Root` for flexibility
- Example in `button.tsx`: `const Comp = asChild ? Slot.Root : "button"`
- Data attributes for styling hooks: `data-slot="component-name"`, `data-variant={variant}`, `data-size={size}`

## Type Safety & TypeScript

**Type Strategy:**
- `strict: true` and `strictNullChecks: true` in `tsconfig.json`
- TypeScript target: `ES2017`
- Module system: `esnext` with bundler resolution

**Patterns:**
- Use explicit return types on functions when they enhance clarity
- Prefer `unknown` over `any` for genuinely unknown types
- Use const assertions (`as const`) for immutable values and literal type inference
- Type narrowing preferred over type assertions
- Example component typing in `components/ui/cypher/button.tsx`:
  ```typescript
  export interface CyphercnButtonProps
    extends React.ButtonHTMLAttributes<HTMLButtonElement>,
      VariantProps<typeof buttonVariants> {
    asChild?: boolean;
    ref?: React.Ref<HTMLButtonElement>;
  }
  ```

## React & JSX Patterns

**Component Structure:**
- Use function components exclusively (no class components)
- Use `"use client"` directive at top of client components
- Use `"use server"` directive at top of server functions
- Call hooks at top level only, never conditionally
- Specify all dependencies in hook dependency arrays correctly
- Example from `use-mobile.ts`: `React.useEffect(() => { ... }, [])`

**JSX Patterns:**
- Use semantic HTML and ARIA attributes
- Nest children between tags, don't pass as props
- Use `key` prop for list elements (prefer unique IDs over array indices)
- Example in `pagination.tsx`: `<nav role="navigation" aria-label="pagination">`
- Add labels for form inputs

**Data Flow:**
- Server Components for async data fetching (per Ultracite guidelines)
- Client Components with event handlers only when necessary
- Use Next.js API routes for dynamic server endpoints
- Example: `app/r/[component]/route.ts` for component registry endpoint

## Async & Promises

**Patterns:**
- Use `async/await` syntax exclusively (not promise chains)
- Always `await` promises in async functions
- Handle errors in async code with try-catch blocks
- Don't use async functions as Promise executors
- Example form submission pattern in `submit-project-form.tsx`:
  ```typescript
  onSubmit: async ({ value }) => {
    try {
      const newProject = await createProject({
        name: value.projectName,
        url: value.url,
      });
      if (typeof newProject === "string") {
        toast.error(newProject);
        return;
      }
      toast.success("Project submitted successfully. Good luck!");
      setIsSubmited(true);
      form.reset();
    } catch {
      throw new Error("Failed to create project");
    }
  }
  ```

**Server Actions:**
- Server functions marked with `"use server"` directive
- Return meaningful data or error messages
- Validate input before database operations
- Example in `server/projects.ts`: Check for duplicates before insertion

## Modern JavaScript & TypeScript

**Patterns Used:**
- Arrow functions for callbacks: `const onChange = () => { ... }`
- Template literals over concatenation: `${item}` in strings
- Destructuring for props and parameters
- `const` by default, `let` only for state that needs reassignment
- Optional chaining (`?.`) and nullish coalescing (`??`)
- `for...of` loops where applicable (seen in registry iteration)

## CSS & Styling

**Approach:**
- Tailwind CSS with utility-first design
- Class composition via `cn()` utility (`clsx` + `tailwind-merge`)
- CVA (class-variance-authority) for component variant management
- Example button variants in `components/ui/button.tsx` and `components/ui/cypher/button.tsx`
- Data attributes for CSS targeting: `data-slot`, `data-variant`, `data-size`

**Imports:**
- Component-level CSS for specialized styling (e.g., cypher button imports `./styles/cyberpunk.css`)

## Security Patterns

**Applied:**
- Add `rel="noopener"` on `target="_blank"` links (enforced by Biome)
- Avoid `dangerouslySetInnerHTML` (avoided throughout codebase)
- Input validation with Zod schemas (e.g., `formSchema` in `submit-project-form.tsx`)
- No eval or cookie manipulation

---

*Convention analysis: 2026-03-04. All conventions derive from Ultracite preset and observed code patterns.*
