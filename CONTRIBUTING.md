# Contributing to ARA 3019 — Fantasy Guide · Kingdoms

Thank you for helping travellers cross imaginary kingdoms safely.

## Ground rules
- **Local-first.** The agent must keep working by opening `index.html` directly in a browser: no account, no server, no network calls, no tracking. Notes, favorites and scores stay in the browser under the `ara3019:` namespace.
- **Trilingual parity.** Every user-facing string, fact, quiz question and guide section exists in English, Português and Español. If you add or change one language, update the other two in the same change; never leave a language behind as a stub.
- **Guide, don't book.** This is a guide inside the fiction. Never add real bookings, payments, or advice presented as real-world travel safety. Costs belong in story terms: coins, favors, songs, secrets and obligations.
- **Honest limits.** Generated routes, customs and dangers are invented for storytelling and play. Keep the fiction framing visible and never present invented kingdoms as real places or history.

## Making a change
1. Open `index.html` locally and try the change in all three languages.
2. Run the tests before committing:

   ```sh
   node tests/run.mjs
   ```

3. If behavior changes, update `README.md`, `README.pt-BR.md`, `README.es.md`, `docs/guide.md` and `examples/scenarios.md` so the documentation still matches the page.
4. Keep commits small and specific: one route, one custom, one translation fix per commit is welcome here.

## Style
- Place names and titles stay identical across languages unless a language has a natural form; record the choice in the guide's glossary spirit — consistency beats cleverness.
- Prefer concrete guiding detail (stages, tolls, etiquette, safer alternatives) over generic fantasy decoration.
- Keep the page dependency-free: plain HTML, CSS and JavaScript in `index.html`.
