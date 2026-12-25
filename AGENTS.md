# stargazer.bio

The public site: static HTML, no build step and no dependencies. Every file at the root is public. Keep `CNAME` and `.nojekyll`.

**Previewing**
- `python3 -m http.server --bind 127.0.0.1 8000` from the root. Check `/`, `/pricing/` and `/login/` at 375px and at desktop width, with and without reduced motion.
- Never submit the access form on `/`: it emails a real request through Formspree, from localhost too. Block or mock requests to `formspree.io` in a browser check.
- `/login/` stops only on a first visit. After **Continue to sign in**, `sign-in-seen` in localStorage sends every later visit straight to Union's sign-in. Clear it to see the page again.

**Editing**
- The home and pricing pages each carry their own copy of the nav, the styles, the `docker run` command and the copy button's script. Change them together. The login page has its own copy of the color tokens.
- The login app's address is in `login/index.html` twice.
- Copy is in product terms: what a limit does, not the machinery behind it.

**Facts kept elsewhere**
- The free tier's limits and how they behave: `StargazerBio/infra`, `tenant.env` (`STARGAZER_LIMIT_*`) and `docs/architecture/app.md`. Runs and tasks past the limits queue. Notebooks are counted separately, and one past the limits is refused.
- A notebook's default idle time: infra's `app/settings.py`.
- The `docker run` command: `StargazerBio/stargazer`, `docs/getting-started.md`.

**Skills**
- Skills for this repo go in `.agents/skills/<name>/SKILL.md`. It has none yet. Like everything else here, a skill is served publicly.

**Git**
- Each change gets its own branch cut from an up-to-date `origin/main`, in a worktree under `.claude/worktrees/`, and a PR. Never commit to `main` or merge a PR: the user does.
