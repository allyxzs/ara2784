# Contributing — ARA 2784 · Habitat Guardian · Cats

Thank you for helping guard the places wild cats live. This project is a local-first, trilingual (EN/PT/ES) wildlife agent: a single static page, no build step, no account, no server, no tracking.

## Ground rules

- **Local-first is a promise, not a feature.** Nothing a guardian records — habitat profiles, water points, conflict logs — may leave the device unless the user explicitly exports it. No analytics, no remote fonts, no third-party requests.
- **Never commit real sensitive locations.** No den sites, camera-trap positions, kill sites or exact water holes in code, docs, issues or examples. Fictional places only, like the scenarios in `examples/scenarios.md`.
- **Cats first, ego last.** Contributions must not encourage baiting, calling in, habituating or handling wild cats.

## Running the tests

```bash
node tests/run.mjs
```

The suite checks the page structure, the three language packs and the local-storage keys. It must pass before and after your change; CI runs the same command on every push and pull request.

## i18n parity (EN/PT/ES)

Every user-visible string exists in English, Portuguese (Brasil) and Spanish. If you add or change a string, update all three packs in the same commit and keep the key order identical. A missing translation is a failing test, not a TODO. When in doubt, write the English, then translate for meaning — a guardian in Acre and a guardian in Misiones should read the same instruction, not a word-for-word calque.

## Making a change

1. Fork and branch from `main`.
2. Keep the page dependency-free: plain HTML, CSS and JavaScript in `index.html`.
3. Run `node tests/run.mjs`.
4. Update `docs/guide.md` in all three languages if behaviour changes, and add a `CHANGELOG.md` entry.
5. Open a pull request describing the guardianship problem your change solves — corridor, water, cover, prey or conflict.

## Reporting problems

Open an issue with your browser, language setting and the steps to reproduce. Do not attach exported JSON containing real locations; recreate the problem with fictional data first.
