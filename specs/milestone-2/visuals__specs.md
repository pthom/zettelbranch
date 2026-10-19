# Milestone 2: the pictures

Pascal asked on 2026-10-14 to be reminded, during Milestone 2, to take the pictures that update the visuals. They are his, taken by hand on claude.ai (no script may touch it); Claude crops them, lays them out and renders the demo offline. Plan step 7 ([milestone-2__specs](milestone-2__specs.md#steps)); the sessions are in [checks-on-claude-ai__specs](checks-on-claude-ai__specs.md). How the 0.1.1 pictures were made: [readme__specs](../done/readme/readme__specs.md).

**Reminder:** each session on claude.ai ends with the pictures listed for it below. The status file keeps the reminder until every row is ticked.

## Why they change

The pictures of 0.1.1 show what 0.2.0 changes: the copied conversation in `<zb-turn>` tags (now quoted labels), the browser dialogs headed "claude.ai" (now forms inside the panel), the panel staying open after naming (now it closes), Markdown marks in the list of messages. A newcomer judges the extension by them (hints, section 4).

## What is there, and what happens to it

| Picture | Shows | Used in | In 0.2.0 |
|---|---|---|---|
| `demo.gif` (14 screenshots) | one branch, start to finish | README, manual | retaken whole; step 3 (the new chat, typing) shorter |
| `start.png` | a chat with the Zettelbranch button | manual | kept |
| `choose.png` | the panel, the branch point chosen | README, manual | retaken (the list without Markdown marks) |
| `tree-name.png` | the browser dialog naming a tree | manual | replaced: the panel's tree form |
| `preview.png` | the preview of the first message | manual | retaken (quoted labels) |
| `new-chat.png` | the filled box and the two steps | README, manual | retaken (quoted labels, no technical line) |
| `first-reply.png` | Claude's first reply | README, manual | retaken (with the first message above it, as claude.ai now shows it) |
| `name.png` | the browser dialog naming a branch | manual | replaced: the panel's naming form |
| `named.png` | after naming | manual | retaken (the panel closes; the button keeps the notice) |
| `tree.png` | the tree in the panel | README, manual | kept, or retaken with the new branches |
| `sidebar.png` | the sidebar with the `sky/` chats | README, manual | kept, or retaken with the new branches |
| new: `install-firefox.png` | Firefox's "Add Zettelbranch" prompt, listing access to claude.ai | README (install), if it helps | taken in session 1 |
| new: `first-message.png` | the branch's first message on screen: header, labels, your question | README | session 2 |
| Chrome Web Store: up to 5 screenshots (1280 x 800) and a small tile (440 x 280) | | the store listing (step 8) | Claude composes them from the pictures of session 2 |

## Session 1

- [x] **F1:** the "Add Zettelbranch" prompt in a fresh Firefox profile, which lists access to claude.ai (2026-10-14, `tests/out/install/`).
- [x] **F2:** not needed: the button showed at once.

## Session 2: the shoot (2026-10-14)

With 0.2.0 on the `sky` demo tree, in four parts. Each picture is a screenshot of the Chrome window alone (Cmd+Ctrl+Shift+4, then Space, then click the window: it goes to the clipboard), pasted in the chat with its name. Claude crops them.

**Before shooting**

- Chrome test profile, `chrome://extensions`: ⟳ on Zettelbranch (0.2.0, with the hint changed after session 2), the spike off.
- Close Chrome's "Continue where you left off" bar.
- Keep the Chrome window at the same size and place for every picture, and leave the panel where it opens (bottom right).
- claude.ai's sidebar collapsed (the icon at the top left), except for `sidebar`.
- Delete `sky/1a`, `sky/1b` and `sky/1a1` (they hold the old tags), so that the new branches get the same addresses and the README's text stays true. Keep `sky/1`.

**Part A: stills, `sky/1a` from Claude's first reply**

- [x] A1 `choose`: `sky/1` with the panel open, message 2 clicked.
- [x] A2 `preview`: after Branch.
- [x] A3 `new-chat`: after Open new chat, `Why are sunsets red and orange?` typed under `MY QUESTION`, the panel's steps visible. Then Send. Taken, but the panel hid claude.ai's Send button (a narrow window): fixed the same day, the panel now moves just above the message box. The README's `new-chat` comes from the demo instead (B3), which shows the fix.
- [x] A4 `first-message`: your message on screen (header, section names, labels), as claude.ai shows it folded.
- [x] A5 `first-reply`: Claude's whole first reply: the summary, the answer, "Branch title: …".
- [x] A6 `name`: after Name this branch, the form.
- [x] A7 `named`: after Rename: the panel closed, the new title at the top; the mouse over the Zettelbranch button, its tooltip showing.

Part A taken on 2026-10-14 (`tests/out/shoot/`, not committed), with Chrome's "Continue where you left off" bar showing: cropped away, as every picture is cropped to the page. `sky/1b` (Mars) was made meanwhile, without pictures of each step.

**Part B: the demo, `sky/1a1` from `sky/1a`'s last reply** (taken 2026-10-14, `tests/out/shoot/B/`, B01 to B10; the first attempt, with the sidebar open, kept in `B-raw/`)

After reloading the extension (the panel's move above the message box). One screenshot at each step, nothing else moving on screen: B1 `sky/1a` with the panel open (Claude's last reply chosen by default); B2 the preview; B3 the new chat, filled, the panel above the message box; B4 `What is the green flash?` typed (half, then whole); B5 Claude's reply, complete; B6 the naming form; B7 after Enter (panel closed, new title); B8 the panel opened again, showing the tree (4 chats); B9 after clicking `1b` in the tree (that chat, the panel showing where you are); B10 after clicking `1` (back at the root).

**Part C: `tree` and `sidebar`**

- [x] C1 `tree`: the panel on `sky/1b`, "Tree sky: 3 chats" (2026-10-14). After Part B, a retake with 4 chats is optional.
- [x] C2 `sidebar`: the sidebar open, its top showing the three `sky/` chats (2026-10-14).

**Part D: `tree-name`**

- [x] New chat, `Why do leaves change colour in autumn?`, wait for the reply, Zettelbranch, Branch. D1 `tree-name`: the tree form. Then Cancel, and delete this chat. Taken 2026-10-14; it proposes "tree", since the panel read the chat before claude.ai titled it (fixed the same day: Branch reads the title again, and would propose "autumn"). Retaken the same day with the fix: the field holds "autumn" (`tests/out/shoot/D1b-tree-name-autumn.png`).

**The demo as a video** (decided and done 2026-10-14): the README and the manual show the MP4 in GitHub's player, saved in the 0.2.0 release's notes (`https://github.com/user-attachments/assets/8ec0c346-1b16-4e5f-856d-6b9d30c5f4f0`), with a link to the GIF for viewers without video. Steps in [the status file](../zettelbranch__status.md#how-a-release-goes-for-the-next-version).

**The shoot is complete** (2026-10-14), and so is Claude's part: the pictures cropped into `docs/images/` (at 1x, about 400 px wide for the panel alone), the demo rebuilt from B01 to B10 (34 s, step 3 about 3 s, 256 colours: the panel's pale green turned beige with 128), `first-message` in the README and the manual. Seen by Pascal and accepted: his first name stays where it occurs inside Claude's summary ("Parent sky/1 in brief: Pascal asked…", in `first-reply.png` and the demo's first steps); `named.png` shows the new title and the Zettelbranch button without the tooltip, which the shot did not catch. Crop scripts kept in the session's scratchpad only.

## The teaser

Made on 2026-10-19, at Pascal's remark: the posts had only the full demo (34 s), and a feed needs a short cut that shows the tree and the sidebar first, especially on X. Not committed: `tests/out/demo/zettelbranch-teaser.mp4`, rendered offline from the shoot's pictures by `cd tests && node make-demo.mjs --teaser` (`--teaser --stills` makes `teaser-stills.png`, a few moments side by side, to review without the video). Source: `tests/demo/teaser.html`.

- **Format:** 17.2 s, 1080 x 1080 (square: the most room in a phone's feed), 30 frames a second, H.264, about 4 MB, no sound (feeds play muted). The screenshots are zoomed in so that they read on a phone, with the icon and a large caption above them.
- **The beats:** (1) claude.ai's sidebar with the four `sky/` chats, zooming in: "Your claude.ai chats, branched into a tree", then "Ordinary claude.ai chats: usable without the extension, on any device" (Pascal, 2026-10-19: say that users are free, nothing is locked in); (2) the panel's tree, "Each branch is a new chat, named by its address"; (3) "Branch from any message"; (4) "The new chat holds the conversation so far", on the branch's first message as claude.ai shows it (the header with the address, the path and where it was forked from, then the labelled messages; at first the box full of instructions for Claude, changed on Pascal's OK the same day); (5) "Claude sums up, answers, and suggests a name". Step 3 lasts 2 s; steps 4 and 5, with two highlights each, about 3 s, and the name card 3.2 s (at first 1.7 s for each step: slowed twice on 2026-10-19, the second time at Pascal's remark that from 8 s on it was "a bit fast to be able to read all"); (6) the name card: the icon, the name, the `sky/` tree, "Private: your chats go nowhere but claude.ai" (Pascal asked whether to say a word about privacy: yes, the first objection on r/ClaudeAI, and no screenshot shows it, so a line on the card rather than a beat), "Free and open source · Firefox and Chrome", the repository's address.
- **Private content:** the same covers as the store's pictures: in the sidebar, only the `sky/` chats show (the chats below them and the account row covered); in the new chat, claude.ai's greeting is covered (the demo's frames).
- **Where it goes:** X and r/ClaudeAI ([posts__specs](posts__specs.md)); the full demo stays in the README, where readers can pause it.

