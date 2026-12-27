# Perimeter Link · HackPerimeter 2026

A student hub for GSU Perimeter College: campus feed, Study Buddies, opportunities,
Ask Perimeter Q&A, and points with rewards.

**Built with AI-assisted development:** most commits were made with Claude, and are labeled that way in the history.

**Team:** [@SheCodeBugg](https://github.com/SheCodeBugg), [@najmaj7](https://github.com/najmaj7), [@Arashinome](https://github.com/Arashinome)

**Live site:** https://shecodebugg.github.io/Hackperimeter/?v=19
**Mobile preview (phone frame):** https://shecodebugg.github.io/Hackperimeter/phone/

## Where things live
- `StudyHub.tsx`: Study Groups (chat servers + study rooms) inside the Buddies tab
- `perimeter-link.tsx`: **the app** (edit this one). It combines the team's earlier versions, which are still in the commit history.
- `src/`, `index.html`, `vite.config.ts`: build setup (rarely need to touch)

## Run it on your laptop
1. Install Node.js (LTS) from https://nodejs.org
2. In VS Code: **Terminal → New Terminal**, then:
   ```
   npm install
   npm run dev
   ```
3. Open the link it prints (usually http://localhost:5173). The page reloads every time you save.

## Deploying
Every push to `main` builds and publishes the site automatically
(GitHub Actions → `.github/workflows/deploy.yml`).
