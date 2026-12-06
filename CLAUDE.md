# CLAUDE.md

Notes on this project (what it is, layout, status) are in `README.md`.

- Read `docs/SPEC.md` for the game spec and progress, `../docs/HUB-PLAN.md` for the hub plan, and `../CLAUDE.md` for folder rules.
- Pushes to `main` deploy to production.
- Put Supabase migrations in `supabase/migrations/`.
- Keep `/api/razorpay/*` paths unchanged. The webhook URL uses them.
- Shared code goes in `platform/`. Game-specific code stays in `games/<game>/`. Do not hard-code OP Quiz into shared tables or routes.
- Never use `useSearchParams` in hub pages. Under `cacheComponents` it left the home grid stuck in a hidden Suspense container.
- Never read `Date.now()` during render. It breaks prerender. Read it, and search params, after mount.
- localStorage shares one origin across the hub. The game uses `opq-*` keys. The post-sign-in return path uses `hibidle-return`. Every new game needs its own key prefix.
- Windows gotcha: never put `Foo.tsx` and `foo.ts` in one folder (tsc TS1149 case clash).
- Audio comes from iTunes Search API preview URLs only. Never rehost audio. Never use a hidden YouTube player.
- `NEXT_PUBLIC_` values bake in at build. Redeploy after changing them.
- Never put service_role/secret keys in the repo or a `NEXT_PUBLIC_` var.
