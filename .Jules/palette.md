## 2026-06-25 - GitHub Markdown Heading Slugification
**Learning:** GitHub's Markdown anchor links completely strip out emojis from heading anchors, and replace ampersands (`&`) with double hyphens if surrounded by spaces (e.g., 'UX & Accessibility' becomes `#ux--accessibility-standards` instead of including a leading hyphen or emojis).
**Action:** When creating Table of Contents links in documentation, omit any emoji prefixes from the target slug, and slugify ampersands with double-hyphens (`--`) to ensure keyboard navigation and link clicking function flawlessly.
