# now.md

What we're working on, one line each. Updated 2026-12-02.

**How this file works**
- One line per project: **status** · next step · where it lives.
- Status words: `active` (touched this week) · `waiting` (on someone/something) · `paused` · `idea` (pinned, not started) · `done`.
- End of a chat → "close out": update that project's line (what changed, next step, link). Chat-born work with no line gets one.
- Start of a chat → "pick up X": read X's line and what it points to.
- Detailed plans live in each project's own repo (Railspike steps, `docs/plans/*_checklist.md`). This file only points at them.
- Public repo: nothing private goes here.

## Active

- **ZenMemes / v3** — `active` · daily work; see open epics below · [zenmemes.com](https://zenmemes.com), [gulkily/v3](https://github.com/gulkily/v3), backlog at Tools → Developer → Backlog
- **Recent readability** (v3) — `active` · mockup made (post text leads, "X replied in Thread" context line, same-thread runs grouped, no repeated opening) → next: Ilya reviews mockup, then one-shot PR · feedback items PF-20261129-B05 + PF-20261104-F69
- **Operator cockpit** (v3) — `active` · Step 1 approved (Option B: live checks + status history); Dec 1 feedback: header pill operators-only, lit modules link to where to act → next: Step 2 · v3 cycle `operator_cockpit`
- **Railspike** — `active` · website refresh epic; first one-number release is v8 · [rlspk/railspike](https://github.com/rlspk/railspike), `railspike-dev/…/website_refresh_checklist`, [railspike.dev](https://railspike.dev)
- **MIT Rap Club site** — `active` · `music_queue` Step 1 approved → next: Step 2; `music_room_setup` (projector/PA sound check) planned · [mitrapclub.com](https://mitrapclub.com), v3 instance `mitrapclub`
- **MIT Rap Club show** — `active` · performing early Dec; freestyle practice · —
- **JetLAG HQ** — `active` · new v3 design + site ID based on jetlagfestival.com; closed instance with members-only lobby · jetlaghq.com

## v3 open epics

Each has a checklist in `gulkily/v3/docs/plans/`. Fill in status as we touch them.

- **Sponsor wall / pledges** — Step 1 of `sponsor_wall` approved (`/support/` page) → next: Step 2 · `pledges_checklist.md`
- **Notifications (owa push)** — `push_subscribe`, `push_on_events` shipped; per-member vs global feeds undecided · `notifications_checklist.md`
- **Private group chats** — `private_key_access` done (PR #403) → next: `private_group_chats` · `private_group_chats_checklist.md`
- **Basic first / IE6** — epic started, cycle `basic_welcome` · `basic_first_checklist.md`
- **Backlog view** — `backlog_view` and `backlog_claims` shipped → next: `backlog_parked` · `backlog_checklist.md`
- **Classic forum config** — demo traditional forum permissions · `classic_forum_checklist.md`
- **Nostr bridge** — Step 1 written, awaiting approval · branch `plans/nostr-bridge`, `nostr_strengths_checklist.md`
- **Local pull, simplified** — `local_pull_simple` Step 1 approved (one Connect button) → next: Step 2
- **Site tour (Pip & Byte)** — 9-scene story drafted; navbar critter mockups wanted · ZenMemes thread

## Waiting / paused

- **Open Door** — `paused` · data-structure decisions made (doors, door keys, helpers); first feature idea: private local overlay replies · v3 concept, notes from voice chat
- **QDB revival ("Snack Time")** — `waiting` · minimal v1 agreed; checking domains · [qdb.us](https://qdb.us)
- **Greater Cambridge Vending Alliance** — `waiting` · pitch a v3 forum once notifications ship · —
- **ArkOS / Buddy** — `?` · meetings, testing, some frontend · —

## Ideas (pinned)

- **Eternal Cypher** — `idea` · never-ending global freestyle, logged to git
- **Prayer site (thywill successor)** — `idea` · last touched Sep 2026
- **Agentic browser-use service** — `idea` · last touched Sep 2026

## Needs triage

These haven't come up in months. Mark them `done`, `paused`, or delete:

- **grove** (personal CRM), **Dedalus** (agent reply system), **v2 PGP forum** — last touched Jul 2026
- **Cypherposium** display page — event was Jul 17–19 → probably `done`
