# Testing Patterns

**Analysis Date:** 2026-03-04

## Test Framework Status

**Testing Setup:** Not detected

**Current State:**
- No test files exist in the project source directories (`/app`, `/components`, `/lib`, `/server`, `/hooks`)
- No testing framework installed (no Jest, Vitest, Mocha, or other test runners in `package.json`)
- No test configuration files (`jest.config.*`, `vitest.config.*`)
- No assertion libraries detected

**Package Manager:** pnpm 9.15.4+

## Running Tests

**Commands Not Currently Available**

The project does not have an established test command. To implement testing, the following setup would be required:

```bash
pnpm install -D vitest @vitest/ui
```

## Recommended Testing Strategy (Not Yet Implemented)

Based on the project tech stack and Ultracite standards, the recommended approach would be:

### Framework Choice

**Vitest** recommended over Jest:
- Faster for Next.js projects
- Native ES modules support
- Better Vite integration
- Lower startup time for TDD workflows

### Test Structure (When Implemented)

**File Organization:**
- Co-located with source files (not separate `__tests__` directory)
- Naming pattern: `{filename}.test.ts` or `{filename}.test.tsx`
- Example locations:
  - `lib/utils.test.ts` alongside `lib/utils.ts`
  - `components/theme-provider.test.tsx` alongside `components/theme-provider.tsx`
  - `server/projects.test.ts` alongside `server/projects.ts`
  - `hooks/use-mobile.test.ts` alongside `hooks/use-mobile.ts`

**Assertion Library:** Vitest built-in assertions + optional `@testing-library/react` for component testing

### Test Patterns to Implement

**Unit Tests:**
- Utility function tests: `cn()`, `absoluteUrl()`, `getPackage()`, `getAllPackageNames()`
- Hook tests: `useIsMobile()` with media query mocking
- Server function tests: `createProject()` with database mocking

**Example Utility Test Pattern:**
```typescript
import { describe, it, expect } from "vitest";
import { cn } from "@/lib/utils";

describe("cn utility", () => {
  it("should merge class names correctly", () => {
    const result = cn("px-2", "px-4");
    expect(result).toBeDefined();
  });

  it("should handle falsy values", () => {
    const result = cn("px-2", false, undefined, "py-4");
    expect(result).toBeDefined();
  });
});
```

**Hook Testing Pattern:**
```typescript
import { describe, it, expect, beforeEach, vi } from "vitest";
import { render, screen } from "@testing-library/react";
import { useIsMobile } from "@/hooks/use-mobile";

describe("useIsMobile", () => {
  beforeEach(() => {
    // Reset window.matchMedia mock before each test
  });

  it("should return false on desktop viewport", () => {
    // Mock window.matchMedia
    // Render component using hook
    // Assert value
  });

  it("should return true on mobile viewport", () => {
    // Mock window.matchMedia for mobile size
    // Assert value
  });
});
```

**Server Function Testing Pattern:**
```typescript
import { describe, it, expect, beforeEach, vi } from "vitest";
import { createProject } from "@/server/projects";

describe("createProject", () => {
  beforeEach(() => {
    // Mock database
  });

  it("should create a new project successfully", async () => {
    const result = await createProject({
      name: "Test Project",
      url: "https://example.com",
    });
    expect(result).toHaveProperty("id");
  });

  it("should return error string if project already exists", async () => {
    // Setup existing project in mock DB
    const result = await createProject({
      name: "Duplicate",
      url: "https://duplicate.com",
    });
    expect(typeof result).toBe("string");
    expect(result).toContain("already added");
  });

  it("should throw error on database failure", async () => {
    // Mock database error
    expect(createProject(...)).rejects.toThrow("Failed to create project");
  });
});
```

**Component Testing Pattern:**
```typescript
import { describe, it, expect } from "vitest";
import { render, screen } from "@testing-library/react";
import { Button } from "@/components/ui/button";

describe("Button Component", () => {
  it("should render button with text", () => {
    render(<Button>Click me</Button>);
    expect(screen.getByText("Click me")).toBeInTheDocument();
  });

  it("should apply variant classes", () => {
    const { container } = render(<Button variant="destructive">Delete</Button>);
    const button = container.querySelector('[data-variant="destructive"]');
    expect(button).toBeInTheDocument();
  });

  it("should handle disabled state", () => {
    render(<Button disabled>Disabled</Button>);
    expect(screen.getByText("Disabled")).toBeDisabled();
  });
});
```

**Form Testing Pattern:**
```typescript
import { describe, it, expect, vi } from "vitest";
import { render, screen, waitFor } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { SubmitProjectForm } from "@/components/forms/submit-project-form";

describe("SubmitProjectForm", () => {
  it("should validate URL format", async () => {
    const user = userEvent.setup();
    render(<SubmitProjectForm />);

    const urlInput = screen.getByLabelText(/URL/i);
    await user.type(urlInput, "invalid-url");

    // Submit form
    // Assert validation error
  });

  it("should submit valid form data", async () => {
    const user = userEvent.setup();
    const mockCreate = vi.fn();
    render(<SubmitProjectForm />);

    // Fill form fields
    // Submit
    // Assert success
  });
});
```

## Coverage Goals (When Testing Implemented)

**Target Coverage:**
- Statements: 80%+
- Branches: 75%+
- Functions: 80%+
- Lines: 80%+

**View Coverage (Future):**
```bash
vitest --coverage
```

## Mocking Patterns (When Implemented)

**What to Mock:**
- Database operations (Drizzle ORM calls)
- External API calls (Vercel Analytics, etc.)
- Browser APIs (window.matchMedia, localStorage)
- File system operations (fs/promises)

**What NOT to Mock:**
- React hooks internals
- Component rendering logic
- CSS utility functions
- Validation schemas (Zod)

**Mock Setup Example:**
```typescript
import { vi } from "vitest";

// Mock database
vi.mock("@/db/drizzle", () => ({
  db: {
    query: {
      projects: {
        findFirst: vi.fn(),
      },
    },
    insert: vi.fn(),
  },
}));

// Mock server action
vi.mock("@/server/projects", () => ({
  createProject: vi.fn(),
}));

// Mock API
vi.mock("@vercel/analytics/server", () => ({
  track: vi.fn(),
}));
```

## Test Fixtures & Factories (When Implemented)

**Fixtures Location:** `tests/fixtures/` (if implemented)

**Factory Pattern Example:**
```typescript
// tests/fixtures/project-factory.ts
export function createMockProject(overrides?: Partial<InsertProject>) {
  return {
    name: "Test Project",
    url: "https://test.example.com",
    ...overrides,
  };
}

// Usage in tests
const mockProject = createMockProject({ name: "Custom Name" });
```

## Current Testing Status & Recommendations

### Immediate Priorities if Testing Added

1. **Server Functions** - Test `createProject()` with database mocking
2. **Validation** - Test form schemas in `submit-project-form.tsx` with various inputs
3. **Hooks** - Test `useIsMobile()` with media query mocks
4. **Utilities** - Test `cn()` and `absoluteUrl()` with edge cases
5. **API Routes** - Test `/api/search` and `app/r/[component]/route.ts` endpoints

### Edge Cases to Cover (if testing added)

**Server Functions:**
- Duplicate project names/URLs
- Invalid input formats
- Database connection failures
- Race conditions in concurrent requests

**Form Validation:**
- Empty inputs
- Invalid URL formats (missing protocol, invalid hostname)
- Name length boundaries (MIN: 3, MAX: 50 characters)
- Special characters in inputs

**Hooks:**
- Viewport resizing
- Initial render state
- Cleanup on unmount

**API Routes:**
- Missing component parameters
- Invalid JSON file requests
- Static generation with missing packages
- Error handling in analytics tracking

### Test Execution (Future)

When testing is implemented:

```bash
# Run all tests
pnpm test

# Watch mode
pnpm test -- --watch

# Coverage report
pnpm test -- --coverage

# Single file
pnpm test -- lib/utils.test.ts

# UI dashboard
pnpm test -- --ui
```

## Code Quality During Development (Current)

**Current Validation:**
- TypeScript strict mode (`strict: true`, `strictNullChecks: true`)
- Biome linting and formatting via Ultracite
- Type checking before building: `pnpm check`
- Pre-commit hooks via Husky enforce linting on staged files

**Commands Available:**
```bash
pnpm check      # Run Biome linting
pnpm fix        # Auto-fix with Biome
pnpm doctor     # Diagnose Ultracite setup
```

---

*Testing analysis: 2026-03-04. No tests currently implemented. Document provides recommended patterns and setup for future test implementation.*
