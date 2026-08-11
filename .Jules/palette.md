## 2026-06-25 - Developer Onboarding DX as UI
**Learning:** In early-stage repositories lacking source code, onboarding documentation and pull request templates serve as the primary "user interface" for developers. Keeping these files scannable, lightweight, and structured directly impacts Developer Experience (DX).
**Action:** Craft high-quality, lightweight READMEs and templates under 50 lines to maintain excellent DX.

## 2026-06-25 - Heading Anchor Navigation UX
**Learning:** GitHub's Markdown slugification completely strips emojis and converts ampersands and spaces in headings, meaning headings like `## 📋 Setup & Lifecycle` must link to `#setup--lifecycle` or `#setup-lifecycle` depending on exact spacing, and `## 🎨 UX & Accessibility Standards` must use `#ux--accessibility-standards` representing the ampersand as a double-hyphen while stripping other symbols. Providing exact matching anchor links is critical for keyboard and screen-reader navigation.
**Action:** Always verify generated HTML/Markdown anchor links and test internal page jumps to ensure smooth scannability and navigation.
