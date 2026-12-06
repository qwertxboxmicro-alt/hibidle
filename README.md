# Hibidle

Hibidle: the game hub for daily browser games (domain `hibidle.com` to be bought; live now at `anime-op-quiz-alpha.vercel.app`). The first game is kikoe, the daily "guess the anime from its opening" game (Heardle-style, clips start at 0.1s).

- Game spec and progress: `docs/SPEC.md`. Hub plan: `../docs/HUB-PLAN.md`. Folder rules: `../CLAUDE.md`.

## Stack

- Next.js on Vercel (project `hibidle`, Git-linked to GitHub `qwertxboxmicro-alt/hibidle`: pushes to `main` deploy to production; other branches get Vercel preview builds behind Vercel login). The hub went live on `main` 2026-11-20.
- Supabase project `hibidle` (ref `meqpyffiuqylljsxupfh`) for shared auth + synced stats; migrations in `supabase/migrations/`.
- Razorpay: verification was withdrawn 2026-11-20 and restarts later on hibidle.com.
- Env vars `NEXT_PUBLIC_SUPABASE_URL` / `NEXT_PUBLIC_SUPABASE_ANON_KEY` live in `.env.local` (gitignored) and Vercel.

## Layout

- `app/(hub)/`: hub pages with a left rail (`/` home, `/charts`, `/friends`, `/chat`, `/me`). CSS scoped under `.hub` in `app/(hub)/hub.css` and `pages.css`.
- `app/op-quiz/`: the kikoe game route. Game code in `games/op-quiz/`, main component `OpQuizGame.tsx`.
- `games/registry.ts`: lists the games.
- `platform/`: shared code (`cloud.ts` auth/sync, `useSupporter`, themes, Turnstile, `hub.tsx` with `useHub()`).
- `components/hub/`: hub UI, incl. code-drawn pixel scenes (`pixel.ts`, `scenes.ts`, `PixelCanvas.tsx`) and `Sprites.tsx` (pixel avatars and icons).
- Old `/?mode|era|type` links redirect to `/op-quiz` (`next.config.ts`).
- Design run notes (references, rounds, critic scores): `cook/` (gitignored, local only).

## Status

- Friends, Chat and leaderboards are demo data until HUB-PLAN P4/P5.
