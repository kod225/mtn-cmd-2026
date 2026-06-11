# Deploy checklist — mtn-cmd-2026

Live target: **https://kod225.github.io/mtn-cmd-2026/**

- [ ] **0. Auth (first time only):** `gh auth login`
- [ ] **1. Push:** from this folder, run — `cd C:\SOVEREIGN\09_SECURE_EXPORTS\mtn-cmd-2026; git init; git add index.html README.md DEPLOY.md; git commit -m "MTN Capital Markets Day 2026 — interactive investigation"; gh repo create mtn-cmd-2026 --public --source=. --remote=origin --push`
- [ ] **2. Enable Pages:** github.com/kod225/mtn-cmd-2026 → Settings → Pages → Build from branch → `main` / `root` → Save.
- [ ] **3. Verify (~1–3 min):** open https://kod225.github.io/mtn-cmd-2026/ — check the six insight charts, the capex hover, the payout slider, and the footer credit/disclaimer all render.
- [ ] **4. Update later:** edit files, then `git add -A; git commit -m "update"; git push` — Pages redeploys automatically.
