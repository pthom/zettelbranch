# Milestone 3: candidates, to triage

Milestone 3 has not started. This file gathers what could go into it, for Pascal's triage: the "later" items of the spec and of Milestone 2's plan, and the ideas drawn from three answers Pascal got from Claude in claude.ai chats and pasted on 2026-10-15 (would Obsidian users care: [obsidian-bridge__findings](../obsidian-bridge__findings.md); how r/ClaudeAI would take it: [posts__findings](../milestone-2/posts__findings.md); an honest review of Zettelbranch: [below](#the-review-2026-10-15-in-short)). Once triaged, Claude writes the plan (`milestone-3__specs.md`) and the questions it needs.

**How to triage:** on each **Triage:** line, write `M3`, `later`, `drop`, or anything else ("M3 if the posts ask for it"). Some can wait for the posts' first replies: the r/ClaudeAI post asks whether a branch should carry the whole conversation or a summary (4), the Obsidian post whether a vault export would help (11).

**Claude Code's proposal:** a Milestone 3 about closing the parenthesis: 1 and 2 (the parent gathers what its branches found, or a branch reports back), and 3 (cross-references), which the review sees as what would earn the Zettelkasten name. 4 if the posts ask for it. Small ones that can ride along: 5, 6, 10.

## The candidates

### Closing the parenthesis

1. **Gather branches** (hints, section 5). A panel button fills the chat's box with the links or addresses of its branches and asks Claude to read them and sum up what each found; you press Send. The probe of Milestone 2 (step 9) showed that Claude finds chats by their title prefix and opens one from its link, with claude.ai's past-chat tools, when "Search and reference chats" is on.
   **Triage:**
2. **Report back to the parent** (new, from the review: "nothing flows back up: a conclusion reached in sky/1a1 doesn't inform sky/1"). The other direction: in `sky/1a1`, a button opens `sky/1a` with its box filled ("From sky/1a1 · The green flash at sunset: …", with the last reply, or a conclusion Claude is asked to write first), and you press Send. It only fills a box, like everything else. Could be one feature with 1: pulled by the parent, or pushed by the branch.
   **Triage:**
3. **Cross-references between distant branches, and backlinks** (spec): a `→ 2b` in a message, and in `2b` the list of chats pointing to it. The review: "Luhmann's system drew its power from cross-references between distant cards, not from the branching addresses. Without those links, what you have is a hierarchical outline." In a vault export (11) they would become wikilinks. The biggest of these candidates.
   **Triage:**

### What a branch carries

4. **A shorter branch: "summary only", or the last turns** (spec: "come later"). Every branch carries its whole ancestry, so each level of a deep tree costs usage again, and a long parent can fill the context (the preview warns past about 100,000 characters). Raised by the review and by the r/ClaudeAI advice, where usage limits are a sore point; the r/ClaudeAI post asks readers which they want. Open: who writes the summary (Claude in the parent, asked first; claude.ai's own `summary` field, not checked).
   **Triage:**
5. **Tool calls in the copy** (new, from the review). Thinking, tool calls and their results are left out without a trace (`extension/conversation.js`, `messageText()`), so Claude in the branch does not know that a web search or a file read happened. A placeholder such as `[web search: "…", not copied]` would say so, as files and images already do. Small.
   **Triage:**

### The tree

6. **Adopt an existing chat into the tree** (new, Claude Code's idea from the review). Give an address under a parent to a chat made another way: claude.ai's own "branch in new chat" if Anthropic ships one (ChatGPT has had one since 2025, says the review, not checked), another fork tool, a summary pasted by hand. The review: if forking becomes native, "the addressing-and-tree layer could still have a niche"; this keeps the tree useful whatever made the chats. Small: a form to pick the parent, then the rename Zettelbranch already does.
   **Triage:**
7. **The banner in each branch** (spec): path, siblings, children, cross-references, each with a one-line summary.
   **Triage:**
8. **A "Branch from here" button on each message** (M1-2 = C).
   **Triage:**
9. **Where the panel sits on a chat page:** open, it covers the right part of claude.ai's message box and its Send button (since 0.1.0); it could keep clear of it, as it does in a new chat.
   **Triage:**
10. **The sidebar sorts by recency** (from the review), so a tree's chats are scattered among the others there; the addresses help through search (typing `sky/`) and through the panel. Two small things: the manual could say "search `sky/` to list a tree" *(to verify by Pascal: what claude.ai's chat search shows for `sky/`)*; and the README, the store and the posts say the tree "shows in the sidebar", which is true of the addresses more than of the tree. That wording could change before the posts, in Milestone 2.
   **Triage:**

### Beyond claude.ai

11. **A bridge to Obsidian** ([obsidian-bridge__findings](../obsidian-bridge__findings.md)): a tree written into a vault as Markdown notes, one per branch, with wikilinks; perhaps a converter of claude.ai's own data export rather than extension code.
   **Triage:**
12. **The Mozilla Add-ons listing** (M2-3 = B): Zettelbranch in Mozilla's store, found by search there.
   **Triage:**
13. **A website** (GitHub Pages), once non-developers can install it, or for an announcement outside GitHub.
   **Triage:**

## The review (2026-10-15), in short

Pascal asked Claude, in a claude.ai chat, for an honest take on Zettelbranch. It read the README of 0.1.2 and looked at what else exists; the tools it names are not checked.

- **Praised:** the tree's state in the chat titles (no lock-in, nothing to sync, readable on mobile and in the apps, survives the extension breaking); a trust posture "unusually strong for this category" (compared with Nodea's extension, which sends exported trees to nodea.ai and needs a Nodea account); you press Send yourself.
- **Weak points:** a branch is not a true fork: the history arrives as one big first message, images, files and artifacts become placeholders, tool calls are left out, and every branch carries its ancestry again (4, 5). Fragile by construction, as the README says. The Zettelkasten framing is "more aesthetic than functional" without cross-references (3). Nothing flows back up (2). The sidebar sorts by recency (10).
- **Novelty, partial:** forking claude.ai chats is a crowded niche: ClaudeKit, AI Chat Fork (which also splits large chats into smaller segments), Claude Branch, Tangent; Nodea Tree and BranchGPT show the hidden branches as a map; canvas tools (Nodea, Flowith, Rabbitholes AI) and front-ends on your own API key (LibreChat, Open WebUI, TypingMind) fork for real. New here is the combination: lasting addresses, names suggested by Claude, the state in the titles, and audit-first security. "I haven't seen another tool that treats forks as a navigable, named, cross-device tree in this way."
- **Bottom line:** "a thoughtful, well-crafted small tool solving a real annoyance", worth trying "for people who do long exploratory research conversations and care about what an extension can access"; for casual users, claude.ai's edit-to-branch or a "summarize so I can continue in a new chat" prompt is enough. Its long-term value depends on surviving claude.ai's changes, and on cross-references. If Anthropic ships a native branch to a new chat, the forking part becomes redundant, but the addresses and the tree could keep a niche (6).
