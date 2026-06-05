# Technical Architecture & Implementation Details

This document outlines the technical architecture, component design, and performance optimizations implemented in the private codebase of the portfolio.

---

## High-Level Architecture

The project leverages a **hybrid architecture** combining **Static Site Generation (SSG)** and **Island Hydration**. This guarantees maximum speed for rendering static content while enabling rich, interactive experiences for specific components.

```mermaid
graph TD
    A[Vercel Global Edge CDN] --> B[Static HTML / CSS / JS Assets]
    B --> C[Astro SSG Engine]
    C --> D[Static Base Template]
    C --> E[React Interactive Islands]
    
    subgraph Astro Pages
        D --> D1[Layouts & Structural Semantics]
        D --> D2[SEO Meta Tags & JSON-LD]
    end
    
    subgraph Hydrated React Components
        E --> E1[Nav Component - client:load]
        E --> E2[WhatIDo Component - client:visible]
        E --> E3[Experience Component - client:visible]
        E --> E4[Projects Component - client:visible]
        E --> E5[Certifications Component - client:visible]
    end
```

---

## Core Technologies & Rationale

1. **Astro (v4.x+)**
   * *Rationale:* Portfolio websites are primarily read-heavy content sites that must load instantly. Astro compiles everything to zero-JS HTML by default, loading JavaScript only for individual interactive sections.
2. **React 19**
   * *Rationale:* Used to manage complex states (such as translation state routing, filter categories for 30+ items, search triggers, and dynamic interactive elements).
3. **TypeScript**
   * *Rationale:* Provides strict compile-time types for translation dictionaries, project schemas, and certification categories, reducing runtime error risks.
4. **Tailwind CSS**
   * *Rationale:* A utility-first CSS framework for implementing high-fidelity designs, custom animation hooks, and seamless system dark/light theme triggers.

---

## Component Hydration Strategy (Astro Islands)

To optimize load times and improve Core Web Vitals, components are hydrated selectively:

| Component | File | Hydration Hook | Rationale |
| :--- | :--- | :--- | :--- |
| **Navigation** | `Nav.tsx` | `client:load` | Hydrates immediately to allow early access to the language selector and theme toggles. |
| **Capabilities Accordion** | `WhatIDo.tsx` | `client:visible` | Defer JS loading until the user scrolls down to see the specializations. |
| **Professional Experience** | `Experience.tsx` | `client:visible` | Loads when the timeline enters the viewport. |
| **Project Showcase** | `Projects.tsx` | `client:visible` | Hydrated when visible to keep initial bundle sizes low. |
| **Certifications Matrix** | `Certifications.tsx` | `client:visible` | Defer heavy lists and image assets hydration until visible. |

---

## Detailed Systems Implementation

### 1. Trilingual Static Internationalization (i18n)

Rather than rendering languages dynamically on the client, the project relies on **static route parameters** generated during the build step.
* **Routing Scheme:**
  * Spanish (Default): `/`
  * English: `/en/`
  * Catalan: `/ca/`
* **Static Translation Dictionary:**
  Translations are structured inside a single, strictly-typed configuration file: `src/i18n/translations.ts`.
  ```typescript
  export interface TranslationDictionary {
    meta: MetaTranslation;
    nav: NavItem[];
    hero: HeroTranslation;
    whatIDo: WhatIDoTranslation;
    experience: ExperienceTranslation;
    education: EducationTranslation;
    competencies: CompetenciesTranslation;
    projects: ProjectsTranslation;
    contact: ContactTranslation;
    footer: FooterTranslation;
    certifications: CertificationsTranslation;
  }
  
  export const translations: Record<'es' | 'en' | 'ca', TranslationDictionary> = {
    es: { ... },
    en: { ... },
    ca: { ... }
  };
  ```

### 2. Matrix-Style Scramble Text Animation

Headings utilize a custom, frame-based scramble decoder when they scroll into view:
1. When a section enters the viewport, an `IntersectionObserver` triggers the custom unscrambler.
2. The element's original content is stored in a data map (`_originalTextMap`).
3. For a duration of 60 to 180 frames (scaled by text length), a ticking `requestAnimationFrame` replaces characters with randomized matching character sets:
   * Lowercase letters are scrambled with `a-z` alternates.
   * Uppercase letters are scrambled with `A-Z` alternates.
   * Numbers are scrambled with `0-9` alternates.
4. Characters are progressively restored from left to right as the animation reaches completion.

### 3. Dynamic Categories Filter Engine

Both the project grids and certification grids implement immediate, non-blocking filters:
* **Certifications Filter:** Users can filter across 6 distinct categories (*Digital Marketing, Artificial Intelligence, SEO, Web Analytics, UI/UX & Data, and Frontend Development*). The component handles the state change dynamically, performs fast array matching, updates visual toggles, and handles progressive pagination (`Show More` details) instantly without fetching external resources.

---

## Web Performance & SEO Optimization (WPO)

1. **Image Optimizations:**
   * Raw visual resources (profile pictures, company logos) are converted to `.webp` format and optimized for resolution.
   * Icons and branding visuals are loaded as inline vector graphics (`.svg`) to eliminate extra network requests and ensure crisp styling.
2. **SEO Metadata Hierarchy:**
   * Proper structured headings layout containing a single main `<h1>` per page locale.
   * Auto-generated canonical mapping rules pointing search crawlers to correct index targets.
   * Alternates definition inside the head to prevent indexing conflicts between locales:
     ```html
     <link rel="alternate" hreflang="es" href="https://davidrueda.vercel.app/">
     <link rel="alternate" hreflang="en" href="https://davidrueda.vercel.app/en/">
     <link rel="alternate" hreflang="ca" href="https://davidrueda.vercel.app/ca/">
     ```
3. **Structured Data (JSON-LD):**
   * The page injects a Google-recommended `ProfilePage` schema detailing professional skills, education, certified credentials, and portfolio links, making the site highly readable for search engines and AI agents.
