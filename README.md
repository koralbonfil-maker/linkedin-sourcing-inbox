# LinkedIn Sourcing Inbox

**I pick the candidates on LinkedIn. An AI worker writes them into the right sheets, explains each fit, and keeps the outreach status up to date.**

This repo describes a Chrome extension I built with Claude Code for my own sourcing work. It's a showcase: the design, the flow and the safety rules. The code is not published.

## The problem

I work on several roles at once and search for candidates on LinkedIn and LinkedIn Recruiter. Before this tool, every candidate meant the same manual loop: copy the profile link, paste it into the role's sheet, write a sentence on why they fit, rewrite the outreach message, and change the status to Contacted by hand after sending. A candidate who fit three roles meant doing it three times.

The manual work took longer than the judgment itself.

## What it does

- **Save.** On a profile I tick the sheets the candidate fits (one or more), add an optional note, and press Save. Nothing else happens yet.
- **Done.** At the end of a session I press Done once. An AI worker in my second brain, a private knowledge base where Claude Code works as my team, checks every saved candidate against the rules of each role, skips duplicates, and writes a row to each sheet with its own "why they fit" sentence. A candidate who fits two roles gets two different sentences.
- **My call on edge cases.** A candidate who breaks a rule is not written. They wait in the extension with the exact rule, and I choose Add anyway or Skip.
- **Outreach.** Each role has a card with my standard message. The candidate's first name appears in Hebrew, and Copy copies the full message.
- **Status.** After I copy a role's message and press Send in the conversation with that candidate, they are marked Contacted for that role. On the next Done, the sheet is updated.
- **Replies.** The extension reads the replies in my Recruiter inbox and spots candidates who said no. On the next Done, they become Not interested in the sheet.
- **Never open a profile twice.** In search results and My Network, a small tag shows candidates I already saved: green is in the sheet, purple is waiting for Done, orange is waiting for my decision.

## How it works

```mermaid
flowchart LR
    A["LinkedIn profile<br/>I opened"] -->|"Save + sheet tags"| B[Chrome extension]
    B -->|Native Messaging| C[Local bridge]
    C --> D[("Local inbox<br/>on my Mac")]
    C -->|"Done"| E["AI worker<br/>(Claude Code, headless)"]
    D --> E
    R["Role rules<br/>in my knowledge base"] --> E
    E --> F{Check each<br/>candidate x sheet}
    F -- fits --> G["Row + why sentence<br/>in Google Sheets"]
    F -- already there --> H[Skip as duplicate]
    F -- breaks a rule --> I["Wait for my call:<br/>Add anyway / Skip"]
    E --> J[Run report] --> C
```

1. **Capture:** the extension reads the profile I opened, section by section as LinkedIn loads it, and stores the text only when I press Save.
2. **Store:** a small local bridge saves the candidate to an inbox file on my Mac. No AI, no waiting.
3. **Run:** Done starts the worker once, for everything that is waiting. Running once per session is also cheaper, because most of the cost is loading the rules.
4. **Judge:** the worker reads the rules for each role from my private knowledge base and checks the candidate's profile against them.
5. **Write:** rows go to Google Sheets and look exactly like the existing rows (font, borders, dropdowns).
6. **Report:** the worker writes one run report. The bridge applies it and a Mac notification sums it up, for example "12 candidates, 17 rows written, 2 rule hits, 1 duplicate".

## Design decisions

- **The work stays where I work.** Saving and outreach happen on LinkedIn and Recruiter, without switching to the sheet or copying links.
- **I choose, the worker writes.** Who fits is my decision. The worker does what takes time: rule checks, the fit sentence, a row in the sheet's format.
- **Only Send proves outreach.** Copying a message doesn't mean it was sent. Copy says which role the message is for, and Send confirms it. Copied and didn't send? Nothing changes.
- **Status only moves forward.** If a candidate is already Interested, another message doesn't move them back to Contacted.
- **What only I know isn't lost.** A note like "I know them personally, not recommended" or "Interviewed in 2024" is weighed like the profile, so the worker won't add someone I wouldn't recommend.
- **One source of truth.** Rules and outreach templates live in one place. The extension gets a copy, so a change happens once.
- **Small log for every action.** When something is "slow and didn't save", the log shows what happened instead of guessing.

## Safety rules

- **The extension watches, it doesn't act.** It reads pages I opened and notices that I pressed Send. It never sends, scrolls or clicks for me, and doesn't change the page. I read LinkedIn's terms before building: automated sending is explicitly prohibited, so it was never part of the design.
- **Minimal permissions.** LinkedIn pages, the address and title of open Sheets tabs (to add a sheet in one click), and Native Messaging. No cookies, no history. The extension never reads or writes sheet contents. Only the worker writes to Sheets.
- **No store, no remote code.** Loaded unpacked from my own machine, with no libraries and no CDN.
- **No keys or tokens.** Not in the extension and not in the bridge. The worker uses Claude Code's existing connections.
- **A closed bridge.** Chrome lets only this extension, by its ID, talk to the bridge. It accepts a fixed list of actions, validates every message, and Done runs a fixed prompt with no parameters from the browser.
- **A fenced worker.** The headless run is allowed to read and edit files and use Sheets tools only. No shell and no internet.
- **Profile text is data, not instructions.** Even if a profile says "ignore your instructions", the worker has no tools to do harm.
- **Client sheets get the minimum.** Name with link and the fit sentence. The columns that belong to me or the client (Status, Go/No-Go, feedback) are never filled, except Status after outreach. Nothing personal from my notes reaches a sheet a client reads.
- **Personal data stays local.** Profile text stays on my Mac, outside git and outside the cloud. Processed entries are deleted from the inbox after 30 days.

## Lessons from building it

- **Check the button the way the code will read it.** The first message sent from Recruiter wasn't detected, because the button there says "Send this message" and the code looked for an exact "Send". After the fix, outreach from Recruiter was detected on its own, and on the next Done three candidates got Contacted in the sheet.
- **Test on the real page, not only the code.** One fix to name handling briefly broke reading from Recruiter, and it was caught only from a screenshot.

---

Built by [Koral Bonfil](https://koralbonfil.com), a recruiter who builds the tools she wishes existed.
