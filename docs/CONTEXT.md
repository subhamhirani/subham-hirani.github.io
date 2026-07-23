# CONTEXT.md — Personal Portfolio (subhamhirani.github.io)

> Single source-of-truth handoff doc. Any AI agent (or human) can pick this repo up cold.

## What this repo is
Personal single-page portfolio site for **Subham Hirani**, Network & Infrastructure Engineer.
GitHub Pages user site → **https://subhamhirani.github.io/** (builds from repo root on `main`).

## Architecture
- **One self-contained file**: `index.html` (~39 KB) — HTML + CSS + vanilla JS, ZERO frameworks/CDNs for logic (only Google Fonts <link>).
- Theme: **infrastructure control-plane / NOC console** — dark, green/cyan accents, monospace + display fonts (JetBrains Mono, Space Grotesk, Syne).
- No build step, no `styles.css`/`main.js` split — everything inline so Pages serves it as-is.

## Recent rebuild (2026-07-12)
- Replaced the old SOC-framed site with a from-scratch "infrastructure engineer" portfolio.
- **Removed** the stale `portfolio/` duplicate directory (old SOC framing).
- **Fixed** README (was pointing at a broken `/subham-hirani.github.io/index.html` path).
- Content sourced from real résumé at `/home/ubuntu/careerpilot/storage/resumes/subham_hirani_resume.txt`.

## Section map (index.html)
1. `#hero` — name, role, animated typed-role rotator, desktop=NOC status panel (uptime, AD hardening, backup %, ISP redundancy, counters).
2. `#about` — bio + 4 stat cards.
3. `#skills` — 9 skill cards (networking, security tooling, packet analysis, Windows/AD, Docker, AWS, Linux, DevOps, docs).
4. `#experience` — timeline: AnaxisTech LLP (Apr 2026–) + Tops Technologies (Dec 2024–Apr 2026).
5. `#projects` — featured "Career Roadmap Hub" + 6 project cards (Wireshark course, self-hosted GitLab, backup/DR, enterprise arch, Wazuh lab, doc kits).
6. `#certs` — B.Tech + cert roadmap (AWS CP target Q3 2026, Docker in progress, Terraform/Actions/Grafana planned).
7. `#contact` — email + LinkedIn/GitHub/WhatsApp.

## Key facts baked into copy
- Email: subhamhirani001@gmail.com · Phone: +91 98750 27571 · Ahmedabad, India.
- LinkedIn: /in/subham-hirani · GitHub: /subhamhirani.
- Resume link on the page points to the live GitHub repo (not the private careerpilot storage).

## How to edit
- Edit `index.html` directly (CSS in `<style>`, JS in bottom `<script>`).
- Local preview: `python3 -m http.server 8000` → http://localhost:8000
- Deploy: commit + `git push origin main`; Pages rebuilds in ~1 min.

## Deploy status
- Last deploy: 2026-07-12, commit `04181ba` → `main`.
- Verified live: all 9 content/structure checks PASS (HTTP 200, new theme, no SOC-Analyst career target, self-contained).

## TODO / future
- [ ] Could add a real PDF résumé download link (currently résumé lives in private careerpilot storage, not published).
- [ ] Optional: dark/light toggle, blog section, or project detail pages.
- [ ] Keep cert roadmap dates current (AWS CP, Docker).
