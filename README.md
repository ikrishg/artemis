# Artemis

A small static site for keeping development logs ("devlogs"): one markdown note per decision, grouped by project.

> **Status: archived project.** This was the source of `devlogs.krishg.com`, which does not currently answer. It never got past a single placeholder entry (`src/content/devlogs/apollo/init.md`), so treat it as a starting point for an Astro content-collections journal, not a finished product. Krish's current site is [krishg.com](https://krishg.com).

![A screenshot of the Artemis website](.github/screenshot.png)

## Introduction

Projects live in `src/content/projects` (markdown or YAML). Devlogs live in `src/content/devlogs/<project>/` and point at a project in their frontmatter. The home page lists projects that have at least one devlog, each project has its own page, and each devlog has its own page with a sidebar.

## Tech stack

- [Astro](https://astro.build/) - Static site generator.
- [Tailwind CSS](https://tailwindcss.com/) - CSS framework.
- [TypeScript](https://www.typescriptlang.org/) - Type-safe JavaScript.

### Astro

The premise is simple, static site generation, content collections and markdown support. Astro is perfect for this use case.

## Deployment

It builds to plain static files (`pnpm build` writes `dist/`), so any static host works. The site URL is set in `astro.config.mjs`; change `site` for your own domain (`robots.txt` and the sitemap follow it).

## Running locally

1. Clone the repository:

   ```bash
   git clone https://github.com/ikrishg/artemis.git
   ```

2. Navigate to the project directory:

   ```bash
   cd artemis
   ```

3. Install dependencies:

   ```bash
   pnpm install
   ```

4. Run the development server:

   ```bash
   pnpm dev
   ```

Needs Node 22.23.4 or newer. `pnpm check` type-checks and `pnpm build` builds.

## License

This source code for this project is licensed under the [MIT License](LICENSE). Feel free to use, modify, and distribute it as per the terms of the license. However, the devlogs showcased on the website are my original work and are protected under copyright law. Please do not use or reproduce them without my permission.
