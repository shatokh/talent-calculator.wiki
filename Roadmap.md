# Project Roadmap: Talent Calculator 🚀

This document outlines the development roadmap for the Talent Calculator project for the RPG game **Skylore**, detailing key phases, features, and their planned implementation sequence.

---

### **I. Project Stabilization & Foundation (Phase 1) 🛠️**

The immediate focus is to ensure the project is stable, reliable, and ready for future development.

1.  **Resolve Current Test Failures & Enhance Unit Tests:**
    * **Objective:** Fix all existing failing unit tests and solidify the unit test suite for the current codebase. This includes resolving Svelte 5 rune-related TypeScript/ESLint issues.
    * **Implementation Details:**
        * Thoroughly review and debug each failing test case.
        * Address TypeScript/ESLint configuration for Svelte 5 runes (`tsconfig.json`, `eslint.config.js`).
        * Ensure 100% passing unit tests for existing features.
    * **Priority:** High (Blocking) 🛑

2.  **Initial End-to-End (E2E) Test Development with Playwright:**
    * **Objective:** Implement foundational E2E tests using Playwright to cover critical user flows and ensure basic application functionality.
    * **Implementation Details:**
        * Set up Playwright testing environment.
        * Write E2E tests for core interactions (e.g., button clicks, basic page navigation).
        * Establish a robust E2E testing pipeline (initially locally).
    * **Priority:** High ✨

---

### **II. Svelte 5 Migration & Core UI (Phase 2) ⚛️🎨**

This phase focuses on upgrading the web application to Svelte 5 and building out the fundamental UI for talent selection.

1.  **Full Web Application Update to Svelte 5:**
    * **Objective:** Migrate the entire web application to Svelte 5, leveraging runes and the new reactivity model.
    * **Implementation Details:**
        * Systematically refactor components to use `$props()`, `$state()`, `$derived()`, and `$effect()`.
        * Update SvelteKit and Vite configurations as needed for Svelte 5.
        * Ensure full compatibility and performance benefits of Svelte 5 are realized.
        * **Verify all existing unit and E2E tests pass after migration.**
    * **Priority:** Critical (Foundational for future features) 🚀

2.  **CI/CD Pipeline Setup & Web Publishing (Vercel):**
    * **Objective:** Implement a robust CI/CD pipeline using **GitHub Actions** for automated testing and deploy the web application to Vercel.
    * **Implementation Details:**
        * **Research & Selection:** Confirm Vercel as the primary publishing platform for its SvelteKit integration and free tier benefits.
        * Configure `.github/workflows/deploy-frontend.yml` (or similar) to automatically:
            * Run unit tests.
            * Run Playwright E2E tests.
            * Build the SvelteKit application.
            * Deploy the built application to Vercel on pushes to the `main` branch.
        * Set up Vercel project and link it to the GitHub repository.
    * **Priority:** High (Enables continuous delivery and streamlines development workflow) 🧪🚢

3.  **Implement Talent Buttons with Pop-up Descriptions:**
    * **Objective:** Create interactive buttons for individual talents, displaying detailed descriptions on hover or click (as a pop-up/tooltip).
    * **Implementation Details:**
        * Design and implement a reusable `TalentButton` component.
        * Integrate a UI library (e.g., DaisyUI's tooltip/modal or a custom solution) for pop-up descriptions.
        * Fetch talent data (name, description, prerequisites, icon) from a static JSON source.
    * **Priority:** High 👆💡

4.  **UI/UX Refinement & Styling (Skylore Palette):**
    * **Objective:** Redesign and implement UI components to align with the general stylistic and color palette of the Skylore game.
    * **Implementation Details:**
        * Analyze Skylore's in-game UI (overall colors, fonts, general shapes).
        * Apply custom CSS/TailwindCSS to achieve the desired visual identity for MVP.
        * Focus on general aesthetic and mood rather than precise component replication initially.
    * **Priority:** Medium (Enhances user experience and brand consistency) ✨🖼️

---

### **III. Talent Tree & Data Integration (Phase 3) 🌳📊**

Building upon the core UI, this phase integrates the full talent tree structure and associated data.

1.  **Implement Full Talent Tree Structure for Each Class:**
    * **Objective:** Develop the UI and logic to display comprehensive talent trees unique to each class.
    * **Implementation Details:**
        * Define robust data structures for talent trees (e.g., nodes, connections, dependencies) based on Skylore mechanics.
        * Create components to render the tree layout, including visual representation of paths and dependencies.
        * Implement logic for talent point allocation, validation, and restriction based on game rules.
        * Allow switching between different classes/talent specializations.
    * **Priority:** High 🧩

2.  **Add Glyph Information for Active Talents:**
    * **Objective:** Display relevant "Glyph" information associated with selected or active talents within the UI.
    * **Implementation Details:**
        * Extend talent data structure to include glyph details.
        * Integrate glyph display directly on the talent button or in the pop-up description for active talents.
        * Visual indicators for talents that have associated glyphs.
    * **Priority:** Medium 📜✨

---

### **IV. Backend Development & Data Management (Phase 4) ⚙️🗄️**

This phase focuses on creating a dedicated backend for dynamic data management, essential before mobile expansion.

1.  **Backend Development & Deployment (Node.js with Express.js, SQLite & Render.com):**
    * **Objective:** Develop a simple, lightweight backend to serve talent and glyph data, allowing for easier, centralized updates, and deploy it to Render.com.
    * **Implementation Details:**
        * **Technology Choice:** Node.js with **Express.js** as the web framework and **SQLite** as the database.
        * Set up Express.js server to handle API requests.
        * Integrate `better-sqlite3` (or `sqlite3`) for database interactions.
        * Design database schema for talents, glyphs, classes, and their relationships.
        * Implement RESTful API endpoints (`GET` for data retrieval, potentially `POST`/`PUT`/`DELETE` for future admin tools).
        * Migrate static JSON data into the SQLite database.
        * Implement initial data seeding script.
        * **Deployment:** Set up a new Web Service on **Render.com**, connecting it to a separate GitHub repository for the backend (or a monorepo if that's decided later). Configure Render to automatically build and deploy the Node.js application.
        * **Consider a separate GitHub Actions workflow for the backend repository** to run tests and linters for the backend code.
    * **Priority:** High (Crucial for scalability and data management) 🔌☁️

---

### **V. Enhanced Glyph Functionality (Phase 5) 💎🔍**

This phase refines glyph management and expands the data model, now leveraging the new backend.

1.  **Improve Glyph Functionality with Specific Glyph Selection:**
    * **Objective:** Allow users to select specific glyphs and see their effects, beyond just displaying basic information, now fetching data from the backend.
    * **Implementation Details:**
        * Implement a dedicated "Glyph Selection" UI (e.g., a modal or sidebar).
        * Enable users to choose from a list of available glyphs for their class/specialization, fetching real-time data from the backend.
        * Logic to validate glyph choices (e.g., primary/minor slots, unique glyphs based on Skylore rules).
        * Display selected glyphs prominently.
    * **Priority:** High ✅

---

### **VI. Mobile Expansion & Automation (Phase 6) 📱🤖**

This final phase expands the application's reach to mobile and strengthens the testing infrastructure.

1.  **Develop Android Version of Talent Calculator:**
    * **Objective:** Create an Android application version of the talent calculator.
    * **Implementation Details:**
        * **Framework Selection:** (TBD - Final decision on a cross-platform framework, potentially CapacitorJS with SvelteKit for maximum code reuse, will be made here).
        * Adapt the web frontend (if using Capacitor) or build a new UI (if using a different native framework) for Android.
        * Configure the Android app to fetch talent/glyph data from the developed backend API.
        * Build and deploy to Android.
    * **Priority:** Medium 📲

2.  **Implement E2E Tests for Android with Appium:**
    * **Objective:** Establish automated E2E testing for the Android application using Appium.
    * **Implementation Details:**
        * Set up Appium test environment (drivers, servers).
        * Write Appium tests to cover critical user flows and features on Android.
        * Integrate Appium tests into CI/CD pipeline for mobile builds (if applicable).
    * **Priority:** High (Crucial for mobile quality) 🧪📱

---

### **VII. Continuous Improvement & Maintenance (Ongoing) ♻️ upkeep**

* **Performance Optimization:** Continuously monitor and improve application performance (web and mobile). ⚡
* **Accessibility (A11y) Review:** Ensure the application is accessible to users with disabilities. ♿
* **Code Refactoring & Documentation:** Regularly refactor code for maintainability and update technical documentation. 📚
* **Data Updates:** Establish a streamlined process for updating talent and glyph data through the backend as Skylore game changes occur (given data changes every ~6 months). 🔄
* **UI/UX Enhancements:** Gather user feedback and continuously refine the user interface and experience. (This could include future more precise UI replication if desired). ✨
* **Browser/Device Compatibility Testing:** Regularly test across various browsers and mobile devices. 🌐