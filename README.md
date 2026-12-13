# 519 AI STARTER — 0원 AI 1인 회사 진단

Free single-page web app for **519 PICK / 519 STUDIO**.

- Live (GitHub Pages): https://bonny0519-cloud.github.io/519-ai-starter/
- Paid product linked from the page: 포스타입 `@519studio` post 23859799 — 0원 AI 부업 스타터 키트, 6,900P (25p PDF).
- What it does: a 3-question diagnostic (daily time / preferred medium / goal) that returns one of six 0-cost AI income pipelines, three free AI tools, a 5-step setup checklist, a realistic timeline, and one ready-to-paste prompt.
- Free, no login, no personal data collected. Answers are kept in `localStorage` only (checklist state).

## Structure

- `index.html` — the whole site (inline CSS/JS, no build step)
- `pretendard-subset.woff2` — self-hosted Korean typeface (SIL OFL), subset to the characters used on the page (~82 KB)
- `og.png` — 1200×630 share card
- `og.html` lives outside the repo (design source for `og.png`, rendered at 1200×630)

## Updating

1. Edit `index.html` (links live in the `LINKS` object at the top of the script).
2. Commit and push to `main`. GitHub Pages rebuilds in about a minute.

```bash
git add -A && git commit -m "Update 519 AI Starter" && git push
```

## Rules

- Brand names only (`519 PICK` / `519 STUDIO`). No personal information.
- Never show a price that differs from the actual checkout price of the linked product.
- No income promises: the page states that results vary and are not guaranteed.
