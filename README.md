# BlackBerry

The BlackBerry system: three products that share one account.

| Product | What it is | Address once GitHub Pages is on |
|---|---|---|
| **BlackBerry Home** | Home dashboard, with install and setup pages | `/home/` |
| **BlackBerry Voice** | Personal assistant for the BlackBerry Passport | `/voice/` |
| **BlackBerry Core** | Cloud platform for accounts and devices | `/core/` |

Live site (after setup): https://djames4.github.io/BlackBerry/

## Files

- `index.html`: start page with links to each product
- `home/index.html`: BlackBerry Home. Contains its Firebase settings (public web keys, not secret)
- `voice/index.html`: BlackBerry Voice
- `core/index.html`: BlackBerry Core screen
- `core/firestore.rules`: security rules to paste into Firebase
- `SETUP.md`: step-by-step setup
- `.nojekyll`: tells GitHub Pages to serve the files as they are

## Status

This is a prototype. Accounts and sync are real once Firebase is set up. Voice input and real device control are not built yet.

Versions and changes are listed in CHANGELOG.md. Current: Home 0.3.1, Voice 0.3.0, Core 0.1.1, rules 0.2.0.
