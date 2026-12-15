# CMS-Brooks-OS

BrooksOS: Brooks's portfolio site, styled as a macOS desktop. Vite + React, deployed on Vercel.

- Content: `src/data/windows.json`. The admin panel saves through `api/save.ts`, which commits to this repo on GitHub.
- Images: Cloudinary (unsigned upload preset, `VITE_CLOUDINARY_*`).
- Portfolio pieces come from `~/Desktop/Files/Practice/Output/<Project>` (Finder tag Portfolio, cover tagged Cover). Never from Kit.

## Secrets
- Nothing secret ever goes in client code or `vite.config.ts` `define`. Anything with a key (Gemini, GitHub token, admin password) runs in `api/` and reads Vercel env vars.
- `.env*` is gitignored except `.env.example`. Keys live in 1Password.

Global rules: `~/.claude/CLAUDE.md`. System map: `~/Projects/mac-config/SYSTEM-MAP.md`.
