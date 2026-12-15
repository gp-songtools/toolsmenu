---
saved-at: 2026-12-15T05:39:36Z
saved-at-sha: 75fcc4d
saved-at-branch: claude/charming-goodall-ugojmp
saved-from-cwd: /home/user/toolsmenu
---

Song spec library 1.7.0 is built and pushed to the session branch `claude/charming-goodall-ugojmp` in all nine repos (toolsmenu, gp-blueprint, lyricpad, earprint, gp-master, gp-producer, framecut, auralyrics-studio, ideawizard) but NOT merged to `main`. Wait for the owner to say "merge all to main", then fast-forward each repo's `main` (check `git merge-base --is-ancestor origin/main HEAD` first; rebase if main moved).

- 1.7.0 replaces the `ACE-Step lyrics` section with `ACE-Step structure` (`ace-step-structure`, heading `## ACE-Step structure`, owner gp-blueprint, right after Structure, one short `[Name - details]` tag per section, no lyrics). `mozart-lyrics` (3000 chars) from 1.6.0 stays. GP Blueprint's `src/spec.js` writes it; its changelog, CLAUDE.md and Help text are updated. Heading name "ACE-Step structure" was my choice; the owner said "ace-step song structure", so rename it if they prefer.
- Before merging Lyricpad, run `tools/stamp-version.sh` and commit the result (its rule), then report the version hash.
- After merging, watch the deploy runs (`gh api repos/gp-songtools/<repo>/actions/runs`); Blueprint's is "Deploy GP Blueprint to GitHub Pages". GP Producer had one test fail once and pass on re-run: treat as flaky unless it recurs.
- Another session builds Spec to AI Music (private repo `gp-songtools/spec_to_suno`, Cloudflare Worker). It still needs to read `## ACE-Step structure` and `## Mozart AI lyrics`; the owner has a prompt for it. Not in scope here.

Do NOT edit any `songspec.js` copy by hand; change `toolsmenu/songspec/songspec.js` and copy it (`node toolsmenu/songspec/check-copies.js` run from /home/user must show no DIFFERS). Repo clones live at `/home/user/<repo>` (the four original scoped ones plus the five added with push access). Push to `main` only on the owner's word; no PRs unless asked. The `gp-songtools.github.io` host is blocked by the proxy: read other repos' files from their clones.

Open: the toolsmenu card icons were switched to each app's tab icon earlier (done and on main); GP Blueprint's ACE-Step card still shows converted ACE lyrics with a Copy button (intentional).
