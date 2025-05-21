# Svelte

Everything you need to build a Svelte project, powered by [`sv`](https://github.com/sveltejs/cli).

# Tailwindcss

A utility-first CSS framework packed with classes like flex, pt-4, text-center and rotate-90 that can be composed to build any design, directly in your markup [`Tailwindcss`](https://tailwindcss.com/)

## Creating a project

If you're seeing this, you've probably already done this step. Congrats!

```bash
# create a new project in the current directory
npx sv create

# create a new project in my-app
npx sv create my-app
```

## Developing

Once you've created a project and installed dependencies with `npm install` (or `pnpm install` or `yarn`), start a development server:

```bash
npm run dev

# or start the server and open the app in a new browser tab
npm run dev -- --open
```

## Building

To create a production version of your app:

```bash
npm run build
```

You can preview the production build with `npm run preview`.

> To deploy your app, you may need to install an [adapter](https://svelte.dev/docs/kit/adapters) for your target environment.

# 🧪 Testing

We use two complementary testing setups:

### 1. Unit tests with Vitest

- **Framework**: [Vitest](https://vitest.dev/)
- **Helpers**: [@testing-library/svelte](https://testing-library.com/docs/svelte-testing-library/), [@testing-library/jest-dom](https://github.com/testing-library/jest-dom)
- **Config file**: `vitest.config.ts`
- **Setup file**: `src/setupTests.ts`

**Install**

```bash
npm install -D vitest @testing-library/svelte @testing-library/jest-dom jsdom vite-tsconfig-paths
```

**Package.json scripts**

```json
{
	"scripts": {
		"test:unit": "vitest"
	}
}
```

**Basic commands**

```bash
# Run all unit tests once
npm run test:unit

# Watch mode (re-runs on file changes)
npm run test:unit -- --watch
```

### 2. E2E tests with Playwright

- **Framework**: [Playwright Test](https://playwright.dev/)
- **Config file**: `playwright.config.ts`
- **Setup file**: `tests/e2e/`

**Prerequisites**

- Node.js ≥14
- Dev server running on `http://localhost:5173` (`npm run dev`)

**Install**

```bash
npm install -D @playwright/test
npx playwright install
```


