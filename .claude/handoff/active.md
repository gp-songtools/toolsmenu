---
saved-at: 2026-12-21T02:36:44Z
saved-at-sha: 16af5bc
saved-at-branch: claude/charming-goodall-ugojmp
saved-from-cwd: /home/user/toolsmenu
---

Song spec library 1.8.0 is merged to `main` and deployed (all nine repos, deploys green on 2026-12-15). Nothing is pending to merge. Pick up only the open items below; ask the owner which one they want.

- Lyricpad's "Copy › Add to song spec" now rewrites `Mozart AI lyrics` (plain tags) and `ACE-Step lyrics` (`[Name - details]`) from its own lyrics. GP Blueprint writes both too; newest write wins. `ACE-Step structure` (1.7.0, Blueprint only) stays. Lyricpad's live version hash was `b3760884`.
- Open: the heading "ACE-Step structure" is my wording; the owner said "ace-step song structure". Ask before renaming: a rename after merge breaks saved files (the library would need to read both names).
- Open: Spec to AI Music now lives in `gp-songtools/ai_music_hub` (renamed from `spec_to_suno`; one Cloudflare Worker, page at `/spec`, owner Peter deploys; read its CLAUDE.md first). It is cloned at `/home/user/ai_music_hub` (shallow, `main`) and registered. Its page source `tools/pages/spec.source.html` already reads `Mozart AI lyrics` (about lines 559 and 842), `ACE-Step lyrics` (about 709) and `ACE-Step style` (about 653); see `SECTION_ORDER` (line 213) and `usedBy` (line 1290). It does NOT read `## ACE-Step structure` (library 1.7.0) at all. To do, only when the owner asks: read `ACE-Step structure` for ACE-Step and ACE Flash (the tag skeleton; the lyrics stay the source of the sung words), add it to `SECTION_ORDER` and `usedBy`, rebuild with `python3 tools/build_page.py tools/pages/spec.source.html`, run `npm test`, and commit the source and `src/pages/spec.js` together. Its CLAUDE.md still says ACE lyrics come from song spec 1.6.0; update that, and `/privacy` if what is stored or sent changes. A push to `main` there deploys the live site: work on a branch and push to `main` only on the owner's word. Branch builds fail in Workers Builds there, so merge with a new commit on `main`.
- Open: the owner said Mozart lyrics should have the sections "without any tags". I chose plain `[VERSE]` tags as the owner picked; if they meant no section lines at all, change `plainTags` in Lyricpad `js/spec.js` and GP Blueprint `src/lyrics.js`.

Do NOT edit any `songspec.js` copy by hand: change `toolsmenu/songspec/songspec.js`, copy it, and run `node toolsmenu/songspec/check-copies.js` from /home/user (no DIFFERS). Lyricpad needs `tools/stamp-version.sh` before each commit and its version hash reported after a push. Push to `main` only on the owner's word; no PRs unless asked.

This container has toolsmenu, auralyrics-studio, ideawizard, gp-randomash and ai_music_hub cloned; the other six repos (gp-blueprint, lyricpad, earprint, gp-master, gp-producer, framecut) must be re-added with add_repo (push access) before touching them. Everything from the last session is already pushed. The gp-songtools.github.io host is blocked by the proxy.
