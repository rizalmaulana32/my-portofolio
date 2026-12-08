# Client-Safe Project State Baseline

This file is part of the target project contract. It holds verified, non-sensitive project facts only.

- traceability_class: `client_safe`
- verified_on: `2026-12-08`
- verified_at_commit: `d70d3d7`
- documentation_discovery: no project documentation found beyond the default Vite template `README.md`; the owner confirmed that no other reference material is available.

## Project Purpose And Boundary

- target_project: `my-portofolio`
- purpose: single-page personal portfolio site for Rizal Maulana, published on GitHub Pages (confidence: high)
- supported_by:
  - `index.html`, `src/App.tsx`, `package.json` (`homepage`)
- in_scope_systems:
  - static frontend only
- verified_unknowns:
  - how the published `gh-pages` branch was last built and whether it matches `main`
  - the live site was not checked

## Stack And Local Commands

| Area | Verified Finding | Evidence |
|---|---|---|
| Package manager | npm | `package-lock.json` |
| Execution environment / version | Node 22.20.0, npm 10.9.3 used for verification; no version is pinned | `package.json` |
| Frontend | React 19, TypeScript 5.7, Vite 6, Tailwind CSS 4, lucide-react | `package.json` |
| Backend / worker | none | `src/` |
| Database / storage | none | `src/` |
| Test stack | none declared; no test files or test script | `package.json` |
| Build command | `npm run build` (type check and bundle passed) | `package.json` |
| Lint command | `npm run lint` (passed) | `eslint.config.js` |
| Run command | `npm run dev` (not run during verification) | `package.json` |
| Deploy command | `npm run deploy` (see constraints) | `package.json` |

## Public System Map

- entrypoints:
  - `index.html` -> `src/main.tsx` -> `src/App.tsx`
- module_roots:
  - `src/App.tsx`: the whole UI, including navigation, content data and all sections
  - `src/index.css`: Tailwind import only
  - `src/assets/`: images and CV file
  - `public/`: favicon image
- route_or_api_map:
  - no router; in-page anchors `#home`, `#about`, `#what-i-do`, `#resume`, `#portfolio`, `#contact`
  - base path `/my-portofolio` (`vite.config.ts`)
- data_and_integration_boundaries:
  - all content is hard-coded in `src/App.tsx`; no network calls or forms
  - outbound links to social profiles
- auth_or_security_boundaries:
  - no authentication; the page publishes contact details by design
- configuration_and_environment_requirements:
  - no environment variables

## Client-Safe Constraints

- known_project_constraints (checked in headless Chromium against a production build):
  - Sections can stay invisible on small screens. A section is shown only when 30% of it is inside the middle 60% of the viewport, which a section taller than about two viewports cannot reach. At 360x640, "What I Do", "Resume" and "Portfolio" never appeared; at 390x844, "Portfolio" never appeared. Evidence: observer options in `src/App.tsx`.
  - The portfolio hover overlay is solid black and hides the project image. `bg-opacity-*` classes have no effect in Tailwind CSS 4; the same applies to the navigation bars. Evidence: `src/App.tsx`.
  - `gh-pages` is not declared in `package.json`, so it is absent after `npm ci` and `npm run deploy` has no local tool to run.
- content_issues (`src/App.tsx`):
  - an experience date reads "July 202 - Present"
  - the sentence "Let me know if you want to tweak anything!" appears in both the About and Contact sections
  - age and years of experience are fixed text
- performance_and_maintenance:
  - `profile.jpg` is about 3.9 MB and `bg.png` about 1.4 MB in the build
  - `npm audit --omit=dev` reported 6 advisories (5 high, 1 moderate) on 2026-12-08, in build tooling packages
- suggested_scan_paths:
  - layout, behaviour and content: `src/App.tsx`
  - build and deploy: `package.json`, `vite.config.ts`
