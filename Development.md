# 🛠 Development

This page explains how to set up a local development environment for **cin-dl**.

---

## Clone the Repository
```bash
git clone https://github.com/iq5sa/cin-dl.git
cd cin-dl
````

---

## Install Dependencies

```bash
npm install
```

---

## Run Locally

Run the CLI without global install:

```bash
node ./bin/cin-dl.js --help
```

---

## Linting & Formatting

Keep the code style consistent:

```bash
npm run lint
npm run format
```

> If ESLint/Prettier are not configured yet, contributors may suggest rules.

---

## Testing

Run tests:

```bash
npm test
```

If no test suite is configured, it’s recommended to add one (e.g., Jest or Vitest).

---

## Branching Strategy

* `main` → stable codebase
* `feat/*` → new features
* `fix/*` → bug fixes
* `chore/*` → maintenance tasks

Example:

```bash
git checkout -b feat/add-quality-option
```

---

## Commit Messages

Use [Conventional Commits](https://www.conventionalcommits.org/):

* `feat: add --quality option`
* `fix: handle network timeout`
* `docs: update README usage`

---

## Pull Requests

* Open against `main`.
* Ensure lint, tests, and docs are updated.
* Use the [Pull Request template](../blob/main/.github/PULL_REQUEST_TEMPLATE.md).

---

✅ Next: See [Contributing](Contributing) for detailed contribution guidelines.