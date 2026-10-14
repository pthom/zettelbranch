# Chrome Web Store: the listing (draft)

Plan step 8 (M2-3 = B: the Chrome Web Store before the posts). The texts to paste into the store's form are in `text` blocks, ready to copy. Drafted by Claude on 2026-10-14 for Pascal's review; Pascal creates the developer account and submits. The dashboard's exact questions change from time to time: what is marked *(to verify)* is checked against the dashboard when Pascal opens it.

## What Pascal does

1. **Done 2026-10-14:** the developer account exists (Pascal's Google account, signed up from Firefox; the dashboard shows no item yet, "Limite d'extensions : 0/2"). Its settings, filled by Pascal the same day: publisher name "Pascal Thomet" (shown as "Offered by"), non-trader ("compte non professionnel"); left: the contact email, shown publicly with the extension, to add and verify. The postal address stays empty: Google requires it only for items that sell something ([set-up-account](https://developer.chrome.com/docs/webstore/set-up-account)). "Créer un éditeur" (a publisher for a group) is not needed. On the way, a sign-in to Chrome itself in the test profile turned on Chrome Sync and installed 11 extensions from Pascal's account there; Pascal removed them and turned sync off the same day, so the test profile holds only Zettelbranch again.
   Originally: sign up at the Chrome Web Store developer dashboard with the Google account to use, pay the one-time 5 USD, and give a contact email (it shows on the listing). Declare a **non-trader** account (a free project, not a business): the EU asks every developer.
2. **Submitted for review, 2026-10-14.** The privacy tab: the single purpose and the site-access justification below, remote code "Non", data: "Communications personnelles" and "Contenu du site Web" only, the three certifications, `PRIVACY.md` as the policy. Distribution: free, public, all regions. The store warned that the host access (the content script on claude.ai) calls for an in-depth review, which delays publication; avoiding it would mean a toolbar click on each visit, two permissions and a background script, so it was accepted. Before that: the item is created (ID `mjbhkldekgmlblpffhocmnooiaioidid`, a draft), from `zettelbranch-0.2.2.zip`; the listing tab filled (description without its first line, category, language "anglais", the pictures, the homepage and `/issues` as support); left empty: the YouTube video, the 1400 x 560 marquee image (optional, shown only if Google features the item), the "URL officielle" ("Aucune": it lists only sites Pascal has verified with Google, unrelated ones). Originally: when this file is approved and the pictures are ready: "New item", upload `zettelbranch-0.2.2.zip` (the release's zip: the icon, and a description the store accepts), fill the tabs from the sections below, submit. Google's review takes a few days, sometimes more for a first item.
3. Once published: the README's Chrome install points to the store, and each later release is uploaded there too (one more step in [how a release goes](../zettelbranch__status.md#how-a-release-goes-for-the-next-version)).

## Two things the package needs first (questions)

- **An icon.** The store asks for a 128 x 128 icon, in the package (manifest `icons`) and on the listing *(to verify: whether the package's icon is mandatory)*; Zettelbranch has none, so Chrome and Firefox show a grey puzzle piece. Proposal: Claude draws a simple one, three linked cards in a small tree, in the panel's brown (`#8a4b2a`), as SVG turned into PNG at 16, 32, 48 and 128 px; Pascal picks among two or three drafts. **Drafts, 2026-10-14:** A three cards in a tree, B the panel's tree on a brown tile, C one card with a side branch; at 128 px with 16 px of padding (Chrome's advice), the small sizes simplified; compared on light and dark, in a toolbar, at 16 px (`tests/out/icon/icon-drafts.png`, not committed). Claude recommends B: the clearest at 16 px, and the brown of the Zettelbranch button. **Chosen: B** (Pascal, 2026-10-14). In `extension/icons/` (16, 32, 48, 128 px) and the manifest, version 0.2.1; sources `tests/demo/icon-128.svg` and `icon-small.svg`, rendered by `node make-demo.mjs --icons`; on the store's tile with a cream ring. 0.2.0 shipped without it: it comes in the next version (0.2.1), before the submission.
- **The Firefox part of the manifest** (`browser_specific_settings`): Chrome ignores it with a warning; the store should accept it *(to verify at upload)*. If not, the store's zip leaves it out, and `AUDIT.md` says why.

## Store listing tab

**Name:** Zettelbranch

**Summary**: the store takes it from the manifest's `description`, 132 characters at most. 0.2.1's (150 characters) was refused at upload on 2026-10-14; since 0.2.2 the manifest holds the line Pascal chose (option 1 of four, his About phrase, 128 characters), so there is nothing to paste. The first draft, unused:

```text
Branch claude.ai conversations into new chats with short addresses (sky/1a), so your chats form a tree you can find your way in.
```

**Description** (plain text, as the store shows it; its first line, the About phrase, was dropped on 2026-10-14, since the summary above it now says it):

```text
When we think, we open parentheses: a side question, an alternative, a detail worth chasing. In a long conversation, every parenthesis lands in the same thread, and soon nobody remembers where it was opened. Zettelbranch opens the parenthesis in a new chat instead: branch from any message, and the main thread stays where you left it.

How it works:
1. Click the Zettelbranch button on claude.ai and choose where the branch starts: after one of Claude's replies, or instead of one of your messages.
2. Zettelbranch opens a new chat holding the conversation so far, with a short header. Type your question and press Send yourself; it never sends anything for you.
3. Claude sums up where the conversation stood, answers, and suggests a name.
4. The chat is named with its address, like sky/1a · Why sunsets are red and orange. Your chats form a tree, shown in the panel with links, and readable in the sidebar on every device.

The name: Zettelkasten (German, "box of index cards") + branch, after the card boxes of Niklas Luhmann, where every card has an address.

Privacy and trust:
- No permissions. It runs only on claude.ai, in your own page.
- It reads a conversation only when you open its panel or click, through claude.ai's own interface, and sends it nowhere but back to claude.ai, into the new chat you open.
- It stores nothing, never reads your login, and never sends a message or deletes anything.
- The code is short and open (MIT), with an audit guide: github.com/pthom/zettelbranch

An early version: claude.ai changes often, and Zettelbranch relies on its web interface. When something breaks, please open an issue on GitHub.

Zettelbranch is an independent project, not made or endorsed by Anthropic. Claude and claude.ai are Anthropic's.
```

**Category:** Productivity, "Workflow & Planning" *(to verify: the store's current categories)*. **Language:** English.

**Graphics** (from the shoot's pictures, composed by Claude, [visuals__specs](visuals__specs.md)):
- the icon, 128 x 128 (above);
- 1 to 5 screenshots, 1280 x 800: the panel choosing where to branch; the new chat with the steps; Claude's first reply; the tree in the panel; the sidebar with the addresses;
- the small promotional tile, 440 x 280: the name and the small `sky/` tree of the demo's title card.

**Made 2026-10-14** (`tests/demo/store.html`, `cd tests && node make-demo.mjs --store`, into `tests/out/store/`, not committed; `sheet.png` shows them all). Google's rules ([images](https://developer.chrome.com/docs/webstore/images)): 1 to 5 screenshots at 1280 x 800, full bleed, square corners; the small tile is required, 440 x 280, little text, saturated colours, must read at half size. So each screenshot has a caption column on the left (360 px) and the shot full bleed on the right, at about 1:1 (the shoot's window is about 1044 px wide, so a caption band above would have blown the shots up). The tile is brown, with the name and a three-line `sky/` tree; the icon goes left of the name once chosen (one line in `store.html`).

1. "Branch from any message": `sky/1`, the panel with the list of messages, Claude's reply 2 chosen.
2. "A new chat that knows the conversation so far": the filled box, "What is the green flash?" typed, the panel's steps (claude.ai's greeting with Pascal's first name covered).
3. "Claude sums up where you were, then answers": the summary, the answer, "Branch title: The green flash at sunset", step 1 checked.
4. "Your chats form a tree": the panel on `sky/1a1`, the tree of 4 chats, "you are here".
5. "Find your way back, on any device": claude.ai's sidebar with the four `sky/` chats (the chats below them covered, the account row out of the crop).

Every picture checked for private content: no other chat title, no account name, no browser tabs or toolbar.

**Links:** homepage and support: `https://github.com/pthom/zettelbranch` (support: its issues).

**Privacy policy address** (privacy tab):

```text
https://github.com/pthom/zettelbranch/blob/main/PRIVACY.md
```

## Privacy practices tab

**Single purpose:**

```text
Zettelbranch branches a claude.ai conversation into a new claude.ai chat holding a copy of the conversation so far, and names the chats with tree addresses so that they form a tree.
```

**Permissions:** none requested. The only access is the content script on `https://claude.ai/*`. Justification, if asked for the site access:

```text
Zettelbranch works only on claude.ai: when you click, it reads the conversation on screen through claude.ai's own interface, opens a new claude.ai chat with a copy of it, and renames claude.ai chats to their tree addresses. It does nothing on any other site.
```

**Remote code:** No. All code is in the package; nothing is downloaded or evaluated.

**Data usage.** The form asks which kinds of user data the item collects. Zettelbranch reads the text of your claude.ai conversations (the store's "Website content", and arguably "Personal communications") and sends it only to claude.ai, into your own new chat, when you click; nothing goes to the developer or anyone else, and nothing is stored. Two honest ways to answer:

- **A (recommended).** Tick "Website content" and "Personal communications", with the three certifications (not sold or transferred to third parties; not used for anything but the single purpose; not used for credit), and give a privacy policy: a short `PRIVACY.md` in the repository saying the above. The safe reading: Google's reviewers see that the extension reads conversations, and the form matches it.
- **B.** Tick nothing, on the reading that "collect" means sending data to the developer or a third party, which Zettelbranch never does. Simpler, but a reviewer may read it otherwise and reject or question the item.

**Chosen: A** (Pascal, 2026-10-14: "ok" after the explanation, A recommended). `PRIVACY.md` is written from the text below, completed with what the panel reads and when, and with the browsers' own update checks; the form links it as `https://github.com/pthom/zettelbranch/blob/main/PRIVACY.md`. The README's Trust section links it.

**Privacy policy** (for A), the first draft, now `PRIVACY.md`:

> Zettelbranch runs only in your browser, on claude.ai. When you open its panel or click its buttons, it reads the conversation on screen through claude.ai's own interface; when you branch, it puts a copy of that conversation into the message box of a new claude.ai chat, which you send yourself; when you name a branch, it renames the chat on claude.ai. It sends nothing to anyone else: no developer server, no analytics, no third party. It stores nothing: what it reads stays in the tab's memory until the tab closes. It never reads your claude.ai login or cookies. The code is open and short; AUDIT.md lists what it never does, with the commands that prove it.

## Distribution tab

Public, all regions, free.
