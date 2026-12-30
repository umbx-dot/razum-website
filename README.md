# Razum Website & Playground

Official website, standard library documentation, cookbook, and client-side WebAssembly playground (`rzc.wasm`) for the [Razum programming language](https://github.com/umbx-dot/Razum).

- Live site: https://razum-beta.vercel.app
- Compiler & toolchain repository: https://github.com/umbx-dot/Razum

## Structure

- `public/` — Static site, generated docs, cookbook, and `/wasm/rzc.wasm`
- `learn.rz` & `server/` — Standalone Razum HTTP server for local preview
- `vercel.json` — Vercel static hosting & WebAssembly MIME/cache configuration

## Regenerating from the Compiler Repo

```bash
cd ../razum
bash scripts/build_rzc_wasm.sh
python3 scripts/build_website.py
```
