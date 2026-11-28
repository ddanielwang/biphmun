# BIPHMUN Official Website

Official web application for **BIPHMUN** (BASIS International School Park Lane Harbour Model United Nations) and **BIPHMUN 2027**, providing delegates, faculty advisors, chairs, and organizing staff with conference information, committee details, schedules, and registration resources.

**Live Site:** [https://biphmun.com](https://biphmun.com)

---

## Overview

The BIPHMUN web platform centralizes public conference information and delegate-facing resources for **BIPHMUN 2027 (February 26–28, 2027)**. Designed for clarity, fast navigation, and maintainability, the site supports active conference operations while keeping the codebase organized for multi-year handover across student leadership and technical maintainers.

### Key Sections & Features

- **Conference Overview & Schedule:** Event dates, venue details at BASIS International School Park Lane Harbour, and key milestones for BIPHMUN 2027.
- **Committees & Topics:** Committee lineups, background guides or topic summaries, and session details.
- **Registration & Secretariat Info:** Guidance for delegations, advisors, and chairs, along with official secretariat contact details (`mun-biph@basischina.com`).
- **Media & Archive:** Event photography, conference highlights, and downloadable resources.

---

## Tech Stack

- **Language:** TypeScript
- **Build Tool & Bundler:** Vite
- **Runtime / Package Manager:** Bun (`bun.lock`, `bunfig.toml`)
- **UI & Styling:** Component-driven frontend (`src/`, `components.json`, ESLint configuration)
- **Testing:** Vitest (`vitest.config.ts`)
- **Deployment & Edge:** Vercel (`vercel.json`)

---

## Getting Started

### Prerequisites

- [Bun](https://bun.sh/) (or a compatible JavaScript runtime/package manager)
- Node.js (if needed for auxiliary tooling or scripts)

### Installation

```bash
git clone https://github.com/ddanielwang/biphmun.git
cd biphmun
bun install
```

### Local Development

```bash
bun run dev
```

### Production Build & Preview

```bash
bun run build
bun run preview
```

---

## Project Structure

```text
biphmun/
├── public/              # Static assets and downloadable files
├── src/                 # Application source code, pages, and UI components
├── AGENTS.md            # Agent / contributor guidelines
├── bunfig.toml          # Bun configuration
├── components.json      # UI component configuration
├── eslint.config.js     # ESLint configuration
├── index.html           # Entry HTML document
├── package.json         # Scripts and dependencies
├── tsconfig.json        # TypeScript configuration
├── vercel.json          # Vercel deployment and routing configuration
├── vite.config.ts       # Vite build configuration
└── vitest.config.ts     # Vitest configuration
```

---

## Deployment

- **Hosting:** Deployed on Vercel with custom domain routing for `biphmun.com`.
- **Workflow:** Pushing changes to the main branch triggers automated builds and deployments on Vercel.

---

## Contact & Secretariat

For delegation inquiries, registration questions, and conference logistics:

- **Student Secretariat:** `mun-biph@basischina.com`
- **Website:** [https://biphmun.com](https://biphmun.com)
