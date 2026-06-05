# David Rueda — Personal Portfolio & Showcase

[![Live Demo](https://img.shields.io/badge/Demo-Live_Preview-red?style=for-the-badge&logo=vercel)](https://davidrueda.vercel.app/en/)
[![Stack](https://img.shields.io/badge/Astro-React-blueviolet?style=for-the-badge&logo=astro)](https://astro.build/)
[![TypeScript](https://img.shields.io/badge/TypeScript-Ready-blue?style=for-the-badge&logo=typescript)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-Design-38B2AC?style=for-the-badge&logo=tailwind-css)](https://tailwindcss.com/)

This repository is the public showcase and documentation center for my personal portfolio. The application source code, configuration files, and assets are kept in a private repository, while this space documents the architecture, roadmap, and features of the project.

---

## Live Demo
* **App URL:** [davidrueda.vercel.app](https://davidrueda.vercel.app/en/)
* **Source Code:** Private

---

## Project Overview
My portfolio is designed to showcase my profile as a **Frontend Developer & Technical SEO Specialist**. Built with speed, responsiveness, and conversion-focused UX in mind, the platform bridges modern web engineering with robust analytical and performance optimization methodologies. 

The website functions as a clean, accessible hub displaying my professional timeline, academic background, certification catalog, core competencies, and interactive personal projects.

---

## Technical Stack
* **SSG & Framework:** [Astro](https://astro.build/) (Static Site Generation for fast loading, using partial hydration via Astro Islands)
* **Frontend Library:** [React 19](https://react.dev/) (Interactive states, dynamic UI components)
* **Styling:** [Tailwind CSS](https://tailwindcss.com/) (Mobile-first responsive design, dark-mode toggle transitions)
* **Language:** [TypeScript](https://www.typescriptlang.org/) (Strict typing, structured interfaces for modular translations)
* **Hosting & CDN:** [Vercel](https://vercel.com/) (Global edge hosting and routing)

---

## Key Features & User Experience

### 1. Trilingual Translation System (EN / ES / CA)
* Dynamic build-time routing with static parameters.
* Fully localized interface for English, Spanish, and Catalan.
* Strict-typed translation dictionaries managed via [translations.ts](https://github.com/druedaro/public-portfolio) (private code).

### 2. Interactive Console HUD & Aesthetic Styling
* Sleek, dark/light theme switching with smooth transitions.
* A specialized HUD layout (Heads Up Display) on larger screens displaying client signaling and geographic coordinates (`41.3851° N // 2.1734° E` - Barcelona).
* Custom unscramble text animators (`data-unscrambled="true"`) that decode headings using high-speed matrix-style tick patterns when sections enter the viewport.

### 3. Specialization Areas (What I Do)
* Expandable accordion services highlighting **Web Development (Clean Code & SOLID)**, **Technical SEO & Indexing (Core Web Vitals, Crawl Budget)**, **e-Commerce & Migrations (Magento, WordPress, PrestaShop)**, and **Web Analytics (GTM, GA4, pixel tracking)**.

### 4. Interactive Projects Showcase
* Modular card layouts showing key information, tags, and actions.
* Direct access to codebases, live demos, and WebM video previews.
* Featured projects:
  * **SEO Compass:** Collaborative SEO management SPA for teams and freelancers (React 19 + TypeScript + Supabase + Vitest).
  * **MovieApp:** Movie search application with infinite scrolling and filtering (React 19 + Supabase + TMDB API).
  * **Budget Calculator:** Estimates generator with dynamic rates and local persistence (React 19 + Tailwind + React Hook Form + Zod).
  * **Pokédex Classic:** Modular Pokémon encyclopedia using PokéAPI (Vanilla JS ES6 + Tailwind CSS).

### 5. Expandable Certifications Catalog
* Supports filtering across multiple categories: *Digital Marketing, Artificial Intelligence, SEO, Web Analytics, UI/UX & Data, and Frontend Development*.
* Expanding catalog with conditional paging toggles (`Show More` / `Show Less`) to manage 30+ official credentials (from UPC, Anthropic, Google, HubSpot, Semrush, etc.).

---

## Screenshots & Visual Showcase
*Below is a visual preview of the portfolio sections. If you are browsing the repository local copy, visual resources can be found in the [screenshots/](file:///Users/david/Desktop/public-portfolio/public-portfolio/screenshots) folder.*

### Hero & Interactive HUD
*Clean dark mode layout featuring the developer profile, quick actions, and the custom console diagnostics HUD.*
![Hero Section Layout](screenshots/hero-layout.gif)

### Specialization Accordions
*Interactive services section displaying technical and technical-marketing specializations.*
![Specialization Section](screenshots/specialization-accordions.png)

### Professional Experience
*A clean vertical experience timeline mapping frontend, full-stack junior, and senior SEO roles.*
![Experience Timeline](screenshots/experience-timeline.png)

### Projects Grid
*Showcase of responsive project cards with tags, live demo buttons, source code links, and interactive WebM previews.*
![Projects Grid](screenshots/projects-showcase.png)

### Certifications Catalog
*Filtered search database for credentials, supporting fast sorting and interactive verified links.*
![Certifications Grid](screenshots/certifications-catalog.png)

---

## Documentation
Additional technical documents are available to dive deeper into the project design:
* **[Architecture & Technical Implementation](docs/architecture.md):** Detailed breakdown of components, Hydration strategies (Astro Islands), and Web Performance Optimization (WPO).
* **[Development Roadmap](docs/roadmap.md):** Log of completed achievements, short-term additions, and long-term product vision.

---

## Privacy & Security
Because the application codebase is hosted in a private repository, this public mirror ensures:
* Zero exposure of deployment configurations, configuration files, and API structures.
* Absolute protection of credentials, private access keys, and analytics client IDs.
* Secure routing and metadata structure optimized for indexing (SEO / GEO).

---

## Author
* **Built and Designed by:** David Rueda Rosas
* **LinkedIn:** [david-rueda-rosas](https://www.linkedin.com/in/david-rueda-rosas/)
* **Contact:** Available via the contact portal on the live site.
