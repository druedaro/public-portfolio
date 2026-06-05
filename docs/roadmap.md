# Development Roadmap

This roadmap tracks the development progress of the personal portfolio platform, classifying milestones into completed achievements, near-term enhancements, and long-term vision.

---

## Completed Milestones

* **SSG Architecture:** Migrated core layout to **Astro** for static build generation.
* **Component Hydration:** Deployed React islands for Nav, Projects, and Certifications, optimizing initial bundle sizes.
* **Dynamic Localizations:** Configured robust, type-safe multi-language dictionary hooks for `es`, `en`, and `ca` translations.
* **Interactive Console HUD:** Deployed HUD diagnostics layout (signal outputs, system alerts, coordinates overlay).
* **Grid Performance:** Engineered immediate filtering lists for certifications (30+ credentials) and personal projects.
* **Visual Effects:** Configured viewport-based `IntersectionObserver` text-decoding unscrambler.

---

## Short-Term Roadmap (1–3 Months)

### 1. WebM Preview Integration
* Record and compress optimized 10-second loop WebM previews for all projects.
* Implement lazy-loading strategies for hover-to-play video preview panels.

### 2. High-Fidelity Case Studies
* Set up detailed markdown-based case studies for the key personal projects (**SEO Compass**).
* Document database structures, API schemas, and layout challenges individually.

---

## Medium-Term Roadmap (3–6 Months)

### 1. Interactive CLI Contact Terminal
* Add a retro interactive CLI terminal modal in the contact section.
* Support queries like `/help`, `/skills`, `/experience`, and `/download-cv` to enhance tech-centric user engagement.

### 2. Progressive Web App (PWA) Setup
* Configure Service Workers and manifest schemas for offline capability.
* Cache structural elements and images to allow cached offline reads.

### 3. Audio Feedback & Subtle HUD Micro-interactions
* Integrate extremely subtle retro key-press audio clicks and visual scanline glitches.
* Ensure all audio events respect the system `prefers-reduced-motion` and include a mute button.

---

## Long-Term Roadmap (6+ Months)

### 1. Google Search Console & Lighthouse Monitor
* Integrate an automated build script checking Search Console URL inspection logs and mobile Lighthouse scores.
* Trigger alerts if page speed diagnostics slip below a score of `95`.

### 2. Headless Content Hub Integration
* Connect structural content arrays to a lightweight headless CMS (e.g., Keystatic or Sanity).
* Allow markdown creation and credential uploads without modifying localized code templates.
