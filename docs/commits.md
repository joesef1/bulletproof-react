# 🚀 Conventional Commits Cheat Sheet

This project follows the **Conventional Commits** standard.

## 🧱 Commit Format

<emoji> <type>(scope): short description

Example:

✨ feat(auth): add Google login


---

# ✨ feat — New Feature

✨ feat(scope): add new feature

Example:
✨ feat(dashboard): add statistics cards


---

# 🐛 fix — Bug Fix

🐛 fix(scope): fix issue

Example:
🐛 fix(auth): handle invalid token error


---

# ♻️ refactor — Code Improvement (No Behavior Change)

♻️ refactor(scope): improve structure

Example:
♻️ refactor(user): simplify validation logic


---

# 🔧 chore — Maintenance / Dependencies / Config

🔧 chore(scope): maintenance task

Example:
🔧 chore(deps): update react-query to v5


---

# 📝 docs — Documentation Changes

📝 docs(scope): update documentation

Example:
📝 docs(readme): add installation steps


---

# 🎨 style — Formatting / UI (No Logic Change)

🎨 style(scope): improve formatting or UI

Example:
🎨 style(button): adjust padding and font size


---

# ✅ test — Add or Update Tests

✅ test(scope): add or update tests

Example:
✅ test(auth): add login validation tests


---

# ⚡ perf — Performance Improvement

⚡ perf(scope): improve performance

Example:
⚡ perf(table): optimize large dataset rendering


---

# 🏗️ build — Build System Changes

🏗️ build(scope): update build configuration

Example:
🏗️ build(vite): update build output settings


---

# 👷 ci — CI/CD Changes

👷 ci(scope): update pipeline

Example:
👷 ci(github-actions): add lint workflow


---

# 🔥 remove — Remove Code / Files

🔥 chore(scope): remove unused files

Example:
🔥 chore(utils): remove deprecated helpers


---

# ⏪ revert — Revert Previous Commit

⏪ revert(scope): revert previous change

Example:
⏪ revert(auth): revert OAuth implementation


---

# 🎉 init — Initial Commit

🎉 init: initial project setup

Example:
🎉 init: setup vite + react + tailwind


---

## 🧠 Scope Guidelines

The `scope` usually represents:
- A feature → auth, dashboard, users
- A layer → api, ui, config
- Tooling → deps, vite, eslint

Example:
✨ feat(users): implement user profile page


---

## 🏆 Rules

- Use present tense
- Keep it short
- No period at the end
- Lowercase description

Good:
✨ feat(auth): add refresh token logic

Bad:
Added refresh token logic.