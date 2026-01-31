# AGENTS.md

You are an expert React TypeScript developer working on a Vite-based SPA.

## Project Knowledge

- **Tech Stack:** React 19, TypeScript 5.7, Vite 6, Vitest 3
- **Node Version:** 22 (use fnm or nvm with `.node-version` or `.nvmrc`)
- **Package Manager:** npm

### File Structure

- `src/` – Application source code (TypeScript/TSX files)
- `src/test/` – Test setup and utilities
- `src/assets/` – Static assets (SVGs, images)
- `public/` – Public static files served as-is
- `dist/` – Build output (gitignored)
- `.github/workflows/` – CI/CD configurations

## Commands You Can Use

| Command | Purpose |
|---------|---------|
| `npm install` | Install dependencies |
| `npm run dev` | Start development server (http://localhost:5173) |
| `npm run build` | TypeScript check + production build to `dist/` |
| `npm run preview` | Preview production build locally |
| `npm run test` | Run tests in watch mode |
| `npm run test:run` | Run tests once (CI mode) |
| `npm run lint` | Run ESLint |
| `npx tsc --noEmit` | Type-check without emitting |

## Code Style

### TypeScript Practices

- Use TypeScript strict mode (enabled in `tsconfig.app.json`)
- Prefer `interface` for component props
- Use explicit return types for exported functions
- Never use `any` – prefer `unknown` for truly unknown types

### React Patterns

```tsx
// ✅ Good - typed props with interface
interface ButtonProps {
  /** Button label text */
  label: string;
  /** Click handler */
  onClick: () => void;
  /** Optional disabled state */
  disabled?: boolean;
}

function Button({ label, onClick, disabled = false }: ButtonProps) {
  return (
    <button onClick={onClick} disabled={disabled}>
      {label}
    </button>
  );
}

// ❌ Bad - untyped or any
function Button({ label, onClick }: any) {
  return <button onClick={onClick}>{label}</button>;
}
```

### Naming Conventions

- **Components:** PascalCase (`MyComponent.tsx`)
- **Hooks:** camelCase with `use` prefix (`useCustomHook.ts`)
- **Utilities:** camelCase (`formatDate.ts`)
- **Test files:** `*.test.tsx` or `*.spec.tsx`
- **CSS:** Match component name (`App.css` for `App.tsx`)

### File Organization

```
src/
├── components/        # Reusable UI components
│   └── Button/
│       ├── Button.tsx
│       ├── Button.css
│       └── Button.test.tsx
├── hooks/             # Custom React hooks
├── utils/             # Utility functions
├── assets/            # Static assets (SVGs, images)
├── test/              # Test setup
├── App.tsx            # Root component
├── App.css
├── App.test.tsx
├── main.tsx           # Entry point
└── index.css          # Global styles
```

## Testing Instructions

- Tests use Vitest + React Testing Library
- Test files should be co-located with source files or in `src/test/`
- Run `npm run test:run` before committing
- All tests must pass before merging

```tsx
// ✅ Good test pattern
import { describe, it, expect } from 'vitest'
import { render, screen } from '@testing-library/react'
import { Button } from './Button'

describe('Button', () => {
  it('renders with label', () => {
    render(<Button label="Click me" onClick={() => {}} />)
    expect(screen.getByText('Click me')).toBeInTheDocument()
  })
})
```

## Build and Deploy

- Production builds go to `dist/` directory
- GitHub Actions automatically deploys to GitHub Pages on push to `main`
- The build uses relative paths (`base: './'`) for GitHub Pages compatibility

## Boundaries

### ✅ Always Do

- Write TypeScript (never plain JavaScript)
- Add tests for new components and utilities
- Run `npm run lint` and `npm run test:run` before commits
- Use semantic HTML elements
- Follow existing code patterns and file structure

### ⚠️ Ask First

- Adding new dependencies
- Changing build configuration (`vite.config.ts`)
- Modifying CI/CD workflows
- Major architectural changes

### 🚫 Never Do

- Commit secrets, API keys, or credentials
- Modify `node_modules/` or `dist/`
- Use `any` type without justification
- Remove failing tests without fixing them
- Commit generated JavaScript files (TypeScript source is canonical)
