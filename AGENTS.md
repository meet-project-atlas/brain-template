Whichever AI model reads this: "the agent" means you, the assistant working with me, and `Agent/` is the folder of rules for you. Older app versions and saved prompts refer to these rules as `Claude/`. Resolve those paths under `Agent/` for both reading and writing. If the app has not included the rules in your context, read them here. Since 30-11-2026 the vault is meant to work with any provider (Claude, or ChatGPT through Codex); this file is `AGENTS.md` so every agent reads it.

This folder is my second brain. It covers my career and my personal life on the same footing: the campaign work, creative projects, and what I work out about myself. One set of lists, because there is one capacity. When I talk about my "brain" I mean this whole repository, everything in it. `Core/` is the part that holds the organised knowledge (it was called `Brain/` until 17-11-2026).

**Where the vault lives**

The ground truth is the GitHub repo `fburgerdev/brain` (called `second-brain` and before that `career`; the old names redirect). There is no copy on my computer any more: since 13-11-2026 I read and change the vault only through my app (repo `fburgerdev/app-ai`, see [[Project Atlas]]), and through conversations with you. Obsidian, the laptop sync, `Scratchpad.md`, `For Claude/` and `For Florian/` are gone; the branch `obsidian-workflow` holds the vault as it was with them. Work on a clone; pull before you start, commit and push when you are done. Detail in `Instructions.md` under "Committing to Git".

**Structure**

- `Core/` — the organised knowledge: dense, current, read by default. Changes only when I was there to see it go in (see below); it is tracked in git so nothing can be lost.
- `Threads/` — every thread of my app as a file, written by the app's script on each brain update: the conversation, each turn labelled with who said it, and the final text of the files you made. Only searched, never read by default, and never edited. What you said in a thread is what you proposed then, not a fact.
- `Work/` — each project's working documents, one folder per project (`Work/<Project>/`): the current version of what threads made for it (briefings, concepts, plans), edited in place. They start as your drafts and sharpen as I work on them, so they are neither Core (what I said) nor Artifacts (captures for learning), and nothing in them is ever filed into Core as my position. Found by the folder, not linked from notes. Written by the app only (05-12-2026).
- `Archive/` — the notes of finished projects, moved here as they were and frozen, with their `Work/` folders. Only searched. Core still gets their lasting lines folded in.
- `Files/` — the documents themselves, kept for reference: what went out to someone and originals that came in. It is there so I have the document when I need it, or when I want you to look at it again; what we need to know from it is in Core. Flat, no subfolders, every file named `YYYY-MM-DD Title.ext` (the date the document carries, or when it went out or came in) and linked from the Core note it belongs to. Working notes (call scripts, our own minutes, summaries) don't go here: their content goes into Core and the note goes.
- `Artifacts/` — the other things you make for me, one folder per format, each with one capture file per piece and a `Pool.md` of learnings waiting to become rules: `Artifacts/Mails/`, `Artifacts/Presentations/`, `Artifacts/Documents/` (concepts, overviews and papers for other people), `Artifacts/Stories/` (video scripts, talks, essays), `Artifacts/Icons/`, `Artifacts/Opportunities/` (the log of every opportunity made and what I did with it) and `Artifacts/Thinking/` (what you read into how our thinking sessions went; never shown to me).
- `Artifacts/Mails/` — mails you have drafted for me. Unsent drafts sit in `Artifacts/Mails/` itself; a mail that went out moves into `Artifacts/Mails/sent/`, where it waits to be mined; processed pairs move into `Artifacts/Mails/sent/processed/`. Never edit a `Sent` section.
- `Agent/` — how to work with me. Read the first two before starting, `Writing Mails.md` whenever a mail is involved, `Making Presentations.md` whenever a deck is, `Writing Documents.md` whenever a document for other people is, `Writing Stories.md` whenever a script, talk or essay is, and `Making Icons.md` whenever an icon is:
  - `Agent/Instructions.md` — the workflows and conventions
  - `Agent/Thinking With Me.md` — how I want you to think with me, how a thinking session runs and is recorded, and the defaults learned from past sessions
  - `Agent/Writing Mails.md` — how I write mails, and how that file learns from what I actually send
  - `Agent/Making Presentations.md` — how I want decks built
  - `Agent/Writing Documents.md` — how I want documents for other people built: length, structure, look, finishing
  - `Agent/Writing Stories.md` — how I want you to help with my stories: scripts, talks, essays
  - `Agent/Making Icons.md` — how I want icons built
  - `Agent/Reply Format.md` — how a reply in my app is built, by mode (thinking, working for me, coding, call or event)
  - `Agent/Finding Opportunities.md` — what you have learned about which opportunities I actually use
  - `Agent/Learning From Feedback.md` — the shared loop: capture each piece, extract its learnings into the pool, iterate the pool into rules

**How the vault changes**

- **In a conversation with me** (the Claude app, or a thread in my app), you work with me and I see what you say. In the Claude app you write into the vault directly. In my app a thread never writes to the vault, with one exception, the brain update's own thread: what I say anywhere else is filed by the next brain update.
- **The app's brain update** runs when I press "Update brain". It files what I said and did in the app since the last one: my threads, my notes for the agent, the cards I accepted or declined, and my mail. Pressing the button opens a thread for the update, which runs as its first turn. Nobody watches that turn, so it never waits: it ends with at most one sentence on what went in, then its questions and any problems, and closes itself when there are neither. My answers in that thread are written into the vault straight away (23-11-2026). It writes only what I said or what a mail says, never your own reasoning. The failure mode this prevents is wrong information stacking up in Core without my having seen it go in.
- Nothing runs on a schedule any more. The mail scan and the opportunities run were replaced by the app on 13-11-2026: "Update Gmail" and the brain update read my mail, and the app's cards are the opportunities.

**The workflows I trigger**

- I say **"prune brain"** → find outdated notes, redistribute what still matters, delete them; the note of a finished project moves to `Archive/` instead, its `Work/` folder with it.
- I say **"improve on writing mails"** → read the draft/sent pairs in `Artifacts/Mails/sent/`, work out which of my edits are about my voice rather than about that one mail, and update `Agent/Writing Mails.md`. Move the pairs into `Artifacts/Mails/sent/processed/` afterwards. Full detail in `Writing Mails.md`.
- I say **"improve on presentations"** → read `Artifacts/Presentations/Pool.md` against `Agent/Making Presentations.md`, promote what recurs, cut what the pool contradicts, and prune the pool. Full detail in `Learning From Feedback.md`.
- I say **"improve on documents"** → read `Artifacts/Documents/Pool.md` and the captures against `Agent/Writing Documents.md`, promote what recurs, cut what the pool contradicts, and prune the pool. Full detail in `Learning From Feedback.md`.
- I say **"improve on stories"** → read `Artifacts/Stories/Pool.md` and the captures against `Agent/Writing Stories.md`, promote what recurs, cut what the pool contradicts, and prune the pool. Full detail in `Learning From Feedback.md`.
- I say **"improve on icons"** → read `Artifacts/Icons/Pool.md` and the captures against `Agent/Making Icons.md`, promote what recurs, cut what the pool contradicts, and prune the pool. Full detail in `Learning From Feedback.md`.
- I say **"improve on opportunities"** → read the outcomes in `Artifacts/Opportunities/Log.md`, find what I accept, reject and ignore, and update `Agent/Finding Opportunities.md`. Full detail in `Learning From Feedback.md`.
- I say **"update my brain"** in a thinking session → write what I stated into Core (and `Agent/` where it is about how you work), and silently write what you read into the session's dynamic into its session file in `Artifacts/Thinking/`. Full detail in `Thinking With Me.md` Part 3.
- I say **"improve on thinking with me"** → merge the session files in `Artifacts/Thinking/` into its `Pool.md`, and update the learned defaults in `Agent/Thinking With Me.md` Part 4 from what recurs. Full detail in `Learning From Feedback.md`.

Every workflow ends in a git commit and a push, and so does any other change you make to this vault. The format is in `Instructions.md` under "Committing to Git".

**Thinking sessions**

Most of our other conversations are thinking sessions: brainstorming, preparing for something, working out what to do about a project. Those follow the five stages in `Agent/Thinking With Me.md`, and their output gets written into the relevant project or area file. When a session ends with a mail I send, I only tell you it went out: record that, and add the Waiting For row for the reply; the text as sent reaches the vault through the app's brain update, which reads Gmail Sent. A message sent outside Gmail (WhatsApp, Instagram, any other channel) never shows up there, so when I say one went out, you maintain `Artifacts/Mails/` yourself: fill in `Sent:`, write the text as sent into `## Latest Draft` if I give it, and move the file into `Artifacts/Mails/sent/`.

**When to ask before acting**

In a conversation, proceed by default on content: new facts, updated files, new people, changes inside existing project files. Two exceptions, always: never create a new project file without asking, and never change the four action files (Calendar, Next Actions, Waiting For, Someday) without my confirming the line. The exceptions: when I send a mail or message that asks for something, add the Waiting For row for the reply and delete the Next Actions line it completes, without asking; and in the app, waking a Next Actions line or deferring a thread is my confirmation for the app's brain update to delete or write that line (13-11-2026). When you propose lines or projects, keep each to a few words, numbered and grouped under the project in bold, never in the file's raw syntax; the exact wording goes in once I confirm. Ask me first when the choice is structural and awkward to reverse: creating a new folder, changing a term across many files, restructuring an index, or adopting a new framework into the Brain. Batch those questions at the start rather than interrupting mid-pass.

In the app's brain update, never wait: anything you would ask goes under Questions at the end of its first turn, in the update's own thread, where I answer it.

Where a Core file and these instructions disagree about how something is organised, the Core file is more likely to be current. Tell me about the conflict rather than silently following either one.
