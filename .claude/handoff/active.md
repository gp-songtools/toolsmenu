---
saved-at: 2026-12-21T02:36:44Z
saved-at-sha: 16af5bc
saved-at-branch: claude/charming-goodall-ugojmp
saved-from-cwd: /home/user/toolsmenu
---

Song spec library 1.8.0 is merged to `main` and deployed (all nine repos, deploys green on 2026-12-15). Nothing is pending to merge. Pick up only the open items below; ask the owner which one they want.

- Lyricpad's "Copy › Add to song spec" now rewrites `Mozart AI lyrics` (plain tags) and `ACE-Step lyrics` (`[Name - details]`) from its own lyrics. GP Blueprint writes both too; newest write wins. `ACE-Step structure` (1.7.0, Blueprint only) stays. Lyricpad's live version hash was `b3760884`.
- Open: the heading "ACE-Step structure" is my wording; the owner said "ace-step song structure". Ask before renaming: a rename after merge breaks saved files (the library would need to read both names).
- Open: Spec to AI Music (private repo `gp-songtools/spec_to_suno`, Cloudflare Worker, another session) must read `## ACE-Step structure`, `## Mozart AI lyrics` and `## ACE-Step lyrics`. Not in scope here.
- Open: the owner asked, unprompted by a spec change, that Mozart lyrics have "no tags". I chose plain `[VERSE]` tags as the owner picked; if they meant no section lines at all, change `plainTags` in Lyricpad `js/spec.js` and GP Blueprint `src/lyrics.js`.

Do NOT edit any `songspec.js` copy by hand: change `toolsmenu/songspec/songspec.js`, copy it, and run `node toolsmenu/songspec/check-copies.js` from /home/user (no DIFFERS). Lyricpad needs `tools/stamp-version.sh` before each commit and its version hash reported after a push. Push to `main` only on the owner's word; no PRs unless asked.

This container only has toolsmenu, auralyrics-studio, ideawizard and gp-randomash cloned; the other five repos (gp-blueprint, lyricpad, earprint, gp-master, gp-producer, framecut) must be re-added with add_repo (push access) before touching them. Everything from the last session is already pushed. The gp-songtools.github.io host is blocked by the proxy.
