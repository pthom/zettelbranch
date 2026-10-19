# Status

What is open, and the next steps. Updated by Claude at the end of each session. Finished work leaves this file for the [done log](done/README.md).

**Last update:** 2026-10-19: a teaser video for the posts, made for Pascal's review; this file brought up to date (Pascal noticed that it still listed the store submission as to do: GitHub showed an older copy, since the commits after 0.2.2 were not pushed yet). Before: Milestone 3's candidates gathered for triage, advice on the posts noted (2026-10-15); 0.2.2 released and submitted to the Chrome Web Store (2026-10-14).

**Repository:** https://github.com/pthom/zettelbranch (public, MIT). Claude pushes only when Pascal asks.

## Where things are

Zettelbranch **0.2.2** is the latest release (2026-10-14), for Chrome: a description of 132 characters at most, which the Chrome Web Store requires; Firefox keeps the signed **0.2.1** (the icon, the same scripts) until Pascal uploads 0.2.2 to Mozilla too (his choice after the store submission, so that both browsers run the same version). Before them, 0.2.0 the same day (the panel's own forms, a readable first message, new pictures, the demo as a video at the top of the README; [done log](done/README.md)). 0.1.2 and 0.1.3 were announced by Pascal on X on 2026-10-13.

- **Firefox:** signed by Mozilla (unlisted, add-on 3095566 on addons.mozilla.org), one-click install from the README, automatic updates through `updates.json` in this repository. Seen working on 2026-10-14: Pascal's main Firefox went to 0.2.0 on "Rechercher des mises à jour" ("Vos modules ont été mis à jour").
- **Chrome:** developer mode ("Load unpacked"), updated by hand; the README tells Chrome users to watch the repository's releases. **The Chrome Web Store: 0.2.2 submitted on 2026-10-14, in Google's review** (item `mjbhkldekgmlblpffhocmnooiaioidid`; an in-depth review, since the extension runs on a site; [store notes](milestone-2/chrome-web-store__specs.md)).
- **Tests** (0.2.2): audit 79/79, unit 67/67, end-to-end 36/36, a real Tiptap editor in Chromium and Firefox 6/6 (`cd tests && npm test`, offline).
- **The repository:** README opening on the demo video (GitHub's player, the GIF as a link), four illustrated steps and one-click install; user manual in `docs/MANUAL.md`; the About text chosen on 2026-10-14; Discussions on; a "Something broke" issue form; private security reports (`SECURITY.md`); a link-preview image.

The story so far (0.1.0 to 0.2.0) is in the [done log](done/README.md). The facts about claude.ai it all builds on: [claude-ai__findings](claude-ai__findings.md#9-checked-on-pascals-account-milestone-0).

## In progress: Milestone 2, ready for a wider audience

Milestones and their state: [the vault's README](README.md#milestones). Milestone 2 started on 2026-10-14; its [plan](milestone-2/milestone-2__specs.md) is decided (M2-1 = A, M2-2 = B, M2-3 = B, M2-4 = A). Steps 1 to 7 and 9 are done: the two sessions on claude.ai, 0.2.0 built, checked and released, the pictures and the demo, the README and the About text. Step 8, the Chrome Web Store: the icon (0.2.1), the store's pictures, `PRIVACY.md`, 0.2.2 submitted on 2026-10-14, in review. Left: the store's approval, then the posts (step 10: drafts written, a teaser video made on 2026-10-19), and the close (step 11).

## Waiting on Pascal

1. **Upload 0.2.2 to Mozilla** (chosen after the store submission): on addons.mozilla.org, "Gérer mes soumissions", Zettelbranch, "Envoyer une nouvelle version", "À vous de jouer", the file `tests/out/release-0.2.2/zettelbranch-0.2.2.zip`, source code "Non"; save the signed `.xpi` into `tests/out/release-0.2.2/` (right-click, "Enregistrer la cible du lien sous…"), and tell Claude.
2. **Watch the teaser** (`tests/out/demo/zettelbranch-teaser.mp4`, 14.2 s, made 2026-10-19 for X and Reddit; [visuals__specs](milestone-2/visuals__specs.md#the-teaser)) and say what to change.
3. **Read the posts' drafts** ([posts__specs](milestone-2/posts__specs.md)) and change what does not sound like you; the proposals of 2026-10-15 are yours to keep or drop.
4. **Triage Milestone 3's candidates** ([milestone-3__findings](milestone-3/milestone-3__findings.md)): a word on each **Triage:** line. Some can wait for the posts' first replies.
5. **The Chrome Web Store account:** the contact email, shown publicly with the extension, if not added and verified yet (the dashboard's settings, then the link Google sends).
6. **Clean up after the sessions of 2026-10-14:** on claude.ai, delete the test chats (`zbtest/render-2`, `zbtest/gather`, the P12 "Test chat", session 2's `zbtest/1`, `/1a`, `/2`, `/2a`, the "autumn" chat of the tree-name picture if it is still there) and the older `zbtest/` and `zbtest2/` chats. In the Firefox test profile, turn Zettelbranch back on (off since P12) and leave it alone: it should update by itself within a day, the test of Firefox's daily check.
7. **Use Zettelbranch for real** and note what bothers you; watch the GitHub issues and Discussions. That feedback guides Milestone 3.
8. **Optional:** ask a person at Anthropic about automated tests, and about Zettelbranch now that others use it (draft from Claude).
9. **Pictures** (reminder, as asked on 2026-10-14): the shoot is done; new ones only if the panel changes again before the posts.

## Waiting on Google

- **The Chrome Web Store review** of 0.2.2 (submitted 2026-10-14): Google emails Pascal when it is approved or has questions. Forward the email, or tell Claude when the listing is live.

## How a release goes (for the next version)

1. Claude builds and tests offline, Pascal checks on the real site (Firefox and Chrome).
2. Pascal uploads the zip to addons.mozilla.org ("Envoyer une nouvelle version", "À vous de jouer", source code: Non) and saves the signed `.xpi` into `tests/out/` (right-click, "Enregistrer la cible du lien sous…": unlisted files are served only to the signed-in owner).
3. Claude checks the `.xpi` against `extension/`, adds the version to `updates.json` (with its SHA-256), and publishes the GitHub release with the versioned files and the version-free copies `zettelbranch.xpi` and `zettelbranch.zip` (the README's install links point to `releases/latest/download/` with those names) and `SHA256SUMS`; then verifies the update chain.
4. Once Zettelbranch is on the Chrome Web Store: Pascal uploads the same zip there too.

A change that Firefox does not need (0.2.2, the store's description) can be released for Chrome only: no Mozilla upload, the release carries the last signed `.xpi` (its own name and `zettelbranch.xpi`, for the README's one-click install), and `updates.json` stays. The unit tests check the store's limits on the manifest (name, description, version).

The demo video of 0.2.0 lives in that release's notes (Pascal dragged it there, so GitHub keeps it); a new demo would go the same way ([visuals__specs](milestone-2/visuals__specs.md)).

## Next for Claude

1. Milestone 2's [plan](milestone-2/milestone-2__specs.md), in this order:
   - once Pascal has saved the signed 0.2.2 `.xpi`: check it against `extension/` (scripts and icons byte for byte, the manifest equivalent, Mozilla's signature); in the v0.2.2 release, `zettelbranch.xpi` becomes 0.2.2, `zettelbranch-0.2.2.xpi` added, `zettelbranch-0.2.1.xpi` removed, `SHA256SUMS` and the notes' Firefox part updated; 0.2.2 added to `updates.json`; the update chain verified; [release-0.2.2__specs](milestone-2/release-0.2.2__specs.md) and the done log say so ("for Chrome only" no longer true);
   - the teaser, once Pascal has watched it: his changes, then the posts' media lines;
   - once the store has published Zettelbranch: the README's and the manual's Chrome install point to the store (`https://chromewebstore.google.com/detail/mjbhkldekgmlblpffhocmnooiaioidid`, checked once live), `<CWS link>` filled in the posts, and each release goes to the store too;
   - done 2026-10-14: 0.2.1 with the icon (B, Pascal's pick); the store's pictures (`tests/demo/store.html`, `node make-demo.mjs --store`, into `tests/out/store/`); `PRIVACY.md` (privacy answer A, Pascal: "ok"); the posts' drafts with answers for the comments ([posts__specs](milestone-2/posts__specs.md)); 0.2.2 submitted to the store;
   - then the close: the finalized note, the folder to `done/`.
2. Milestone 3: its candidates are gathered for Pascal's triage in [milestone-3__findings](milestone-3/milestone-3__findings.md) (the spec's later items, and the ideas from three answers pasted on 2026-10-15: Obsidian, r/ClaudeAI, a review). Once triaged, Claude writes its plan.
3. `spike/` is kept for now (P1, P9 to P12). Delete it when it is no longer useful (git keeps it).

## Not checked, for later

- Firefox's daily update check on its own, without a click (the click runs the same chain, seen working): the Firefox test profile, left alone, should show it.
- What claude.ai's own `summary` field holds (filled for most chats): could feed the banner's one-line summaries.
- The page title's format; an attachment made by a paste.
- Other Chromium browsers (Edge, Brave, Arc), and Firefox for Android.
