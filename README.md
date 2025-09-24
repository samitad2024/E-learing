<div align="center">

# 🚗 Driving School Learning Platform (UI)

[![Deployed on Vercel](https://img.shields.io/badge/Deployed%20on-Vercel-black?style=flat&logo=vercel)](https://vercel.com/yohannes-s-projects/v0-driving-school-ui)
[![Built with v0](https://img.shields.io/badge/Generated%20with-v0.app-000?style=flat)](https://v0.app/chat/projects/XuBnUmfor6R)
[![TypeScript](https://img.shields.io/badge/TypeScript-5+-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Next.js](https://img.shields.io/badge/Next.js-15-black?logo=next.js)](https://nextjs.org/)
[![TailwindCSS](https://img.shields.io/badge/TailwindCSS-4.x-38BDF8?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)

</div>

## 📌 Overview

This project is a modular, modern UI for a Driving School learning platform. It includes pages for Courses, Quizzes, User Profile, Settings, and more. The app is built with **Next.js App Router**, **TypeScript**, **Tailwind CSS (v4)**, and **Radix UI primitives** wrapped in custom components.

Originally scaffolded / iterated via [v0.app](https://v0.app), the repository now serves as a conventional codebase suitable for continued manual development, CI/CD, and production deployment.

## ✨ Key Features (Current / In-Code)

- Responsive layout with sidebar + top navigation (`components/layout`)
- Theme switching (light / dark) via `next-themes`
- Reusable UI components (button, card, progress, switch, badge, inputs)
- Course listing page with dynamic route placeholders (`/courses/[id]`)
- Quiz pages with dynamic route support (`/quizzes/[id]`)
- User account pages (`/profile`, `/settings`, `/login`)
- Centralized utility + type definitions (`lib/`)
- Image assets under `public/` for illustrations / placeholders

## 🧱 Tech Stack

| Layer | Tools |
|-------|-------|
| Framework | Next.js 15 (App Router) |
| Language | TypeScript |
| Styling | Tailwind CSS v4, CSS Modules (global layer) |
| UI Primitives | Radix UI + custom wrapper components |
| Forms | react-hook-form + zod (validation) |
| Theming | next-themes |
| Charts / Visuals | recharts (planned usage) |
| Build / Deploy | Vercel |

## 📁 Project Structure (High-Level)

```
app/
	layout.tsx        # Root layout (providers, structure)
	page.tsx          # Home / landing page
	courses/          # Courses listing + dynamic course pages
	quizzes/          # Quiz index + dynamic quiz pages
	login/            # Auth placeholder
	profile/          # User profile UI
	settings/         # Account / preferences
components/
	layout/           # Navbar, Sidebar
	ui/               # Reusable UI primitives (button, card, etc.)
	theme-provider.tsx
lib/                # constants, types, utility functions
public/             # Static images & placeholders
styles/             # Global styles (Tailwind entry)
```

## ⚠️ Dependency Note (React 19 vs Peer Constraints)

The project currently specifies `react@^19` / `react-dom@^19`. Some dependencies (e.g. `@remix-run/react@2.x`) still declare a peer dependency on `react@^18`. This can trigger install resolution conflicts with `npm`.

Options:
1. (Recommended for stability) Downgrade to React 18: `npm install react@18 react-dom@18 --save-exact`
2. Keep React 19 and force install ignoring peer conflicts: `npm install --legacy-peer-deps`
3. Remove unused packages that introduce the conflict (e.g. if `@remix-run/react` is not actually used in code).

> Audit usage before deciding. Currently, `@remix-run/react` is not imported in the source tree; consider removing it to simplify.

## 🚀 Getting Started (Local Development)

Prerequisites:
- Node.js 18+ (LTS recommended)
- Package manager: `pnpm` (preferred, lockfile present) or `npm`

### Using pnpm (Preferred)

If PowerShell blocks the pnpm shim, temporarily bypass execution policy for the session:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
npm install -g pnpm
pnpm install
pnpm dev
```

### Using npm (Fallback)

```powershell
npm install --legacy-peer-deps
npm run dev
```

Then visit: http://localhost:3000

## 🔧 Scripts

| Script | Description |
|--------|-------------|
| `npm run dev` | Start local dev server (Next.js) |
| `npm run build` | Production build |
| `npm start` | Start production server (after build) |
| `npm run lint` | Run Next.js / ESLint checks |

## 🌐 Environment Variables

Currently no `.env` variables are required for basic rendering. Introduce a `.env.local` for future features such as:

```
NEXT_PUBLIC_API_BASE_URL=
NEXT_PUBLIC_ANALYTICS_WRITE_KEY=
```

Never commit real secrets. Ensure `.env*` is ignored (already configured in `.gitignore`).

## 🧪 Testing (Planned)

Not yet configured. Suggested stack:
- Unit: Vitest or Jest
- E2E: Playwright
- Type safety: TypeScript + `tsc --noEmit`

## 🛠 Development Guidelines

- Co-locate component-specific styles / logic
- Favor composition over prop drilling; extract hooks when stateful logic grows
- Keep `lib/types.ts` as the canonical source for shared DTO / model types
- Use `zod` schemas alongside form definitions for validation + inference
- Keep UI primitives accessible (follow Radix patterns)

## 🗺 Roadmap / Potential Enhancements

- [ ] Remove unused packages (Svelte, Vue, Remix) to slim bundle
- [ ] Add authentication (e.g. NextAuth/Auth.js or custom JWT)
- [ ] Add course progress persistence (DB + API routes)
- [ ] Implement quiz engine with scoring + attempt history
- [ ] Add dashboards / analytics visualizations (using Recharts)
- [ ] Add i18n (next-intl)
- [ ] Add testing + CI pipeline (GitHub Actions)
- [ ] Lighthouse performance & accessibility tuning

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Install deps & run dev server
4. Commit with clear conventional messages (e.g. `feat: add quiz timer`)
5. Open a Pull Request describing changes / screenshots

## 📄 License

No explicit license yet. Consider adding an open-source license (e.g. MIT) if community contributions are expected.

## 📬 Support / Contact

Open an Issue for bugs / feature requests. PRs welcome.

---

Made with curiosity, modern web tooling, and a vision for safer roads. 🛣️

