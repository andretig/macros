# Macros

A personal calorie, macro and water tracker that installs on iPhone as a Home Screen app and works offline.

Live at https://andretig.github.io/macros/

Food logs are stored only on the device (localStorage). Use **Backup & Restore** in the app to keep a copy.
When changing files, bump `VERSION` in `sw.js` so installed copies update.

## AI photo logging
`ai.js` is a browser bundle of `@anthropic-ai/sdk` (built with esbuild from a small wrapper). It calls Claude (`claude-opus-5-5`) directly from the phone with the user's own API key, which is kept only in that phone's localStorage.
