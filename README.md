# DEMO

This repo includes [Open Generative AI](https://github.com/Anil-matcha/Open-Generative-AI), an open-source AI image, video, audio and lip-sync studio powered by [MuAPI](https://muapi.ai). It lives in [`open-generative-ai/`](open-generative-ai/) and keeps its own MIT license (see `open-generative-ai/LICENSE`).

## Run the studio

You need Node.js 20+ and a MuAPI API key. The app asks for the key the first time you open it.

```bash
git clone --recurse-submodules https://github.com/SHASHVATKHARE/DEMO.git
cd DEMO/open-generative-ai
npm install
npm run build:packages
npm run dev
```

Then open http://localhost:3000/studio.

If you cloned without `--recurse-submodules`, run `git submodule update --init --recursive` from the repo root first. The studio's workflow, agent and design-agent packages are git submodules pinned to the same commits upstream uses.

For production, run `npm run build && npm start`. See `open-generative-ai/README.md` for Docker and the Electron desktop builds.

## Updating from upstream

The code was copied from upstream commit `7746dd2` (2026-11-25). To pull in later changes, copy the newer upstream files over `open-generative-ai/` and update the submodule pins to match.
