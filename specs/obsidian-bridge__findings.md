# Obsidian users, and a bridge to their vault

An idea noted on 2026-10-15. Pascal asked Claude, in a claude.ai chat, "Would that interest Obsidian people?", and pasted the answer here; its substance is below, then Claude Code's view. Input for the posts (Milestone 2, step 10; the advice on the other channels is in [posts__findings](milestone-2/posts__findings.md)) and a Milestone 3 candidate.

## The answer, in short

**Somewhat, but probably not in the form it has now.**

Why it could appeal to them:

- The Zettelkasten crowd overlaps heavily with Obsidian users, and Luhmann's addresses (Folgezettel) are a topic they care about. `sky/1a1` will catch the eye of those who number their notes that way.
- The project's specs are an Obsidian vault: a sign of kinship.

Why it might fall flat as it is:

- **Local-first.** Obsidian users keep their thinking in plain Markdown files they own. Zettelbranch's tree lives in claude.ai's chat titles, on Anthropic's servers: they cannot link to it, search it with their notes, or keep it if they leave. Their first question would be "how do I get this into my vault?", and today there is no answer.
- **Folgezettel is contested.** A large camp says digital links make sequential addresses unnecessary: Luhmann needed them because paper cards had to sit somewhere. Enthusiasm from one camp, skepticism from the other. That makes discussion, but the pitch should not rest on the Zettelkasten label alone.
- **They have tools already** *(not checked)*: canvas plugins such as Caret and Augmented Canvas branch LLM conversations as nodes on an Obsidian canvas, stored locally; Copilot for Obsidian and Smart Connections chat with your notes. Those users sidestep claude.ai's interface altogether.

What would make it compelling: **a bridge**, an export that writes a branch tree into a vault as Markdown notes:

- one note per branch, named by its address;
- frontmatter: address, parent, a link back to the claude.ai chat, the date;
- wikilinks to the parent and the children;
- a short summary at the top rather than the whole transcript.

Then Zettelbranch is no longer "a nicer way to organize Claude chats" but "a way to grow my Zettelkasten through conversations with Claude", a much stronger story for them. The planned cross-references between branches would map naturally onto wikilinks.

If it is shared there anyway: the Obsidian forum's "Share & showcase", r/ObsidianMD, r/Zettelkasten, the zettelkasten.de forum. Present it honestly as a claude.ai tool inspired by Luhmann, not an Obsidian tool, and **ask whether a vault export would be useful**. That question would probably get more replies than the tool itself, and it tells whether the bridge is worth building.

## Claude Code's view

- **The posts.** The r/Zettelkasten draft already says "not an Obsidian plugin", and Perec is out of the posts (M2-4 = A). What the answer adds: end that post with the question about a vault export. Proposed as an optional ending in [posts__specs](milestone-2/posts__specs.md#rzettelkasten-or-the-obsidian-forum); Pascal decides.
- **Two ways to build the bridge**, if the replies ask for it:
  - **In the extension:** a panel button "Export this tree" that saves the notes as a download. A content script can start a download without any permission, so "no permissions" still holds; but it is new code to audit, a file written to the user's disk (`PRIVACY.md` and `AUDIT.md` would say so), and several notes means either a zip (a small zip writer, since there are no dependencies) or one file holding the whole tree.
  - **Outside the extension:** a small converter that reads claude.ai's own data export (Settings, Privacy, "Export data", a `conversations.json` *(to verify: the format today)*), finds the chats named like `sky/1a · …`, and writes the vault. The extension does not change at all, it works for chats made without it, and it is fully local-first. It could live in this repository, or become an Obsidian plugin. Claude Code would start here.
- **The summary at the top of each note:** claude.ai keeps a `summary` field for most chats (what it holds is not checked, see [status](zettelbranch__status.md#not-checked-for-later)); the data export may hold it too. Failing that, the note's topic, from the title.
