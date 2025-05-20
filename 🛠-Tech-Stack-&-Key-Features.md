## 🛠 Tech Stack & Key Features

### Framework & Language
* **SvelteKit (v2)** with **TypeScript** for fast, type-safe full-stack routing.
* **Vite** as the dev/build engine.

### Styling & UI
* **Tailwind CSS (v4)** for utility-first responsive design.
* **daisyUI** plugin for accessible, themeable components.
* **Prettier** + `prettier-plugin-svelte` + `prettier-plugin-tailwindcss` for auto code formatting.

### Linting & Quality
* **ESLint** (with `eslint-plugin-svelte` + `eslint-config-prettier`) enforcing best practices.
* **lint-staged** hooked into **Husky** pre-commit to run Prettier & ESLint on changed files only.

### Testing
* **Vitest** + `@testing-library/svelte` + `jsdom` for unit tests.
* **Playwright Test** for E2E scenarios against a real browser (`/e2e` directory).

### CI/CD
* **GitHub Actions** workflow (`.github/workflows/units.yml`).
* Runs on `push` & `pull_request` to `dev`/`master` branches.
* Steps: `checkout` → `install` → `lint` → `type-check` → `unit tests`.