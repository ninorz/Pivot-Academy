## 2026-06-25 - Developer Onboarding DX as UI
**Learning:** In early-stage repositories lacking source code, onboarding documentation and pull request templates serve as the primary Developer Experience (DX) "user interface". Keeping these files scannable and structured directly impacts usability.
**Action:** Craft lightweight, high-quality documentation and templates to maintain excellent DX.

## 2026-06-25 - Clean Heading Anchors
**Learning:** GitHub's Markdown slugification completely strips emojis and converts ampersands and spaces in headings, meaning headings like `## 📋 Setup & Lifecycle` must link to `#setup--lifecycle` or `#setup-lifecycle` depending on exact spacing, and `## 🎨 UX & Accessibility Standards` must use `#ux--accessibility-standards` representing the ampersand as a double-hyphen while stripping other symbols. Replacing ampersands with "and" prevents double-hyphens and ensures clean navigation anchors.
**Action:** Avoid ampersands in headings to ensure robust and clean Markdown anchor links.
