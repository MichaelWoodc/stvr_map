# Chatham County STVR map

## Protected locations

Locations discovered for potentially unlicensed rentals are not published in readable form. Public files leave them out (counts and percentages stay), and the full versions are encrypted in `vault/`. Pages load `vault.js`, which asks for the password once, remembers it in a cookie, and then shows everything.

- `node tools/vault.mjs unlock` puts the full files back in the working folder. Run it before using or editing the data files or running other tools.
- `node tools/vault.mjs lock` encrypts them again. Run it before every commit, and never commit while unlocked.
- `node tools/vault.mjs check` reports any managed file with a protected location still readable.

The tool needs Node 20.11 or later. `tools/vault.config.json` lists the managed files. New data files that contain matched locations must be added there.
