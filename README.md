# Writing Lab

Live preview: https://writing-lab.onrender.com/

The complete Writing Lab Node/SQLite app, published as a self-contained Render release. It includes seven personal and application essay types, a unified Editorial Academy design, and English, Uzbek and Russian interface languages.

## Run

Use Node 24.13+ (24.x). Run `node server.mjs`. No dependency installation is required for this bundled release. The server binds PORT on 0.0.0.0 and serves both the UI and /api.

## Render

The included render.yaml selects Free compute and the free checklist provider. Build: `node --check server.mjs`. Start: `node server.mjs`. Health check: `/api/health`. Configure COOKIE_SECURE=true, ALLOW_LOCAL_EMAIL=false, AI_PROVIDER=demo, STORAGE_MODE=ephemeral and DATABASE_PATH=/tmp/writing-lab/writing-lab.sqlite.

**Temporary preview:** Free Render storage resets on restart, redeploy or idle spin-down. The app displays this limitation. Download/export your work. No paid disk or database is provisioned. This is not a persistent production service.

## Source and rebuild

Writing-Lab-MVP.zip contains the complete editable source, tests and project documentation. Extract it, run `npm ci`, `npm run build`, then `node scripts/build-render-bundle.mjs /absolute/release/directory`. The packager bundles the actual production server and built assets using esbuild; it does not substitute a static mock. No user database, account session or private environment file is included.

Academic brown noise is available in the Writing Studio and sidebar, with Play/Pause and remembered volume. Playback never starts automatically. The audio is generated in the browser without an external audio service.

AI_PROVIDER=demo makes no AI API calls and produces no official exam scores. Email delivery requires a separately configured operator adapter.
