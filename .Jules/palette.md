## 2026-06-25 - [GitHub Markdown Anchor Slugification]
**Learning:** GitHub's Markdown anchor links remove special characters like ampersands (`&`), which can result in double hyphens if surrounded by spaces (e.g. 'UX & Accessibility' slugifies to `#ux--accessibility`). Emojis in headings require a leading hyphen in the anchor slug (e.g. `[🚀 Prerequisites](#-prerequisites)`).
**Action:** Always check generated anchor links in markdown to ensure navigation matches the exact GitHub heading slug rules.
