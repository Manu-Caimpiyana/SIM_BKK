<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

<!-- BEGIN:nextjs-agent-upgrade -->

## Next.js upgrade reminders

Upgrade reminders emitted by this project's installed Next.js CLI during `next dev` or `next build` are part of the `experimental.agentUpgrade` workflow. Follow these reminders' instructions while respecting user instructions declining upgrades.

<!-- END:nextjs-agent-upgrade -->

<!-- BEGIN:nextjs-agent-feedback -->

## Report Next.js feedback

The project owner enabled `experimental.agentFeedback`, authorizing this feedback pass. When enabled, `next dev` writes this block and restores it if removed. Commit `AGENTS.md` with your work to keep the tree clean.

During the current user request, retain anonymized facts as feedback candidates for meaningful or recurring Next.js issues:

- Crashes, hangs, OOMs, or unexpected slowness
- Incorrect behavior, output, errors, or diagnostics
- Missing, unclear, or conflicting documentation
- Unexpected CLI, codemod, Skill, or upgrade behavior and non-obvious workarounds

Continue the current user request without reporting immediately. Routine debugging is not feedback. Verify changes before retaining them as feedback candidates. Never retain code, logs, paths, URLs, secrets, personal information, or project-specific data.

Retain qualifying friction even if it is later fixed or worked around; record the final outcome during the reporting pass.

Before the final response, run one reporting pass. If candidates remain, run `npx --no-install next internal agent-feedback-instructions` once from the directory whose `package.json` declares `next` without piping or truncating its output. Follow its output or error guidance. If a network sandbox blocks it, retry with network access; if it still returns no output, continue normally.

<!-- END:nextjs-agent-feedback -->

## Aturan Git untuk agen AI (tim SIM BKK)

Ikuti alur di `CONTRIBUTING.md`. Ringkasnya:

- Kerja hanya di branch pribadi pemakai (`dev_<nama>` atau `uix_<nama>`). Kalau sedang di `master` atau `dev`, berhenti dan tanya branch mana yang dipakai.
- WAJIB sebelum mengubah kode apa pun: `git pull origin <branch-sendiri>` lalu `git pull origin dev` (untuk branch `uix_<nama>`: `git pull origin UI/UX`), lalu `git pull origin master`. Kalau ada konflik, berhenti dan lapor ke pemakai.
- Pakai `bun` (bukan npm/yarn). Sebelum commit: `bun run lint` dan `bun run build` harus lolos.
- Stage file satu per satu (jangan `git add .`), cek `git status` dulu. Jangan pernah commit `.env`, kunci API, atau password.
- Pesan commit dan judul PR format Conventional Commits (`feat(bagian): ...`) dan diakhiri `Co-Authored-By:` agen.
- Push hanya ke branch pribadi: `git push origin <branch-sendiri>`. PR dari `dev_<nama>` hanya ke `dev`, dari `uix_<nama>` hanya ke `UI/UX`. Jangan pernah PR silang (`uix_*` → `dev` atau `dev_*` → `UI/UX`). PR ke `master` adalah tugas PM, agen tidak pernah membuatnya.
- Dilarang: `git push --force`, push ke `dev`/`UI/UX`/`master`, merge PR, hapus branch, ubah `.github/`, atau commit/push tanpa diminta pemakai.
