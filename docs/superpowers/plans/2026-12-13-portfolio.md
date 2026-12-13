# Portfolio Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Publish the engineering portfolio specified in `../specs/2026-12-13-portfolio-design.md`.

**Architecture:** Keep `index.html` self-contained. Build the explorer and mobile menu from `FILES`, using the existing `activate` handler.

**Tech Stack:** HTML, CSS, JavaScript, GitHub Pages.

---

- [ ] Check the baseline with `rg '1090|238|Отзыво' index.html`. Expect stale claims.
- [ ] Update `README.md`, metadata, profile, terminal, experience and contacts in `index.html`. Replace the old project summaries with five case files and three technical notes. Keep the existing timeline and contact icons.
- [ ] Check `Object.keys(FILES).length === 12` and all `data-open` destinations. Serve locally with `python3 -m http.server 8765 --bind 127.0.0.1`. Open each entry at desktop and mobile widths, test tab closure, contact navigation and all three HH destinations.
- [ ] Run `git diff --check`, commit the reviewed files, `git push origin main`, and verify the live title, files and contacts at https://andrew-jahn.github.io/.
