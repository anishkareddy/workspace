# Workspace — System Handbook

This repo hosts a single-file personal workspace app (`index.html`) served via GitHub Pages.
This handbook exists so any future Claude session (or human) can pick up development or operations
with zero prior context. **Start every new dev session by reading this file.**

## What this is

A private workspace for a VC investor (UK VCT, invests at Series A/B):

- **Week** — weekly task tracker (4 lanes, day groups, carry-forward)
- **Notes** — notebooks → sections → pages; rich editor (tables, callouts, code, toggles, boards)
- **Network** (v10.6, replaces Outreach in the nav) — see "v10.6" below. Built from her Outlook
  meetings + Affinity notes; never re-holds what Affinity already has. The old Outreach data is kept
  read-only as "Old outreach log (archive)" (footer link / palette).
- **Outreach** (archive since v10.6) — investor-networking CRM: This week / Meetings / Contacts / Companies tabs.
  **Single-entry model: the meeting is the source of truth.** Logging a meeting auto-creates or
  updates the contact, stamps lastContactDate, can set the contact's next step, and the contact's
  deal history (table column, tooltip, Excel) is DERIVED from its meetings — contact-level
  dealsShared/dealsReceived fields are legacy-read-only (still counted, never edited via UI).
  Contact modal = 8 essentials + collapsible "More details" + inline meeting history with a
  prefilled "Log meeting" shortcut. One-click "Copy for Affinity" per meeting; Excel button is
  tab-contextual (contacts vs meetings).
- **Deal Radar** (PAUSED by default since v10.6 — Settings → Sections) — UK+EU pre-seed/seed tracker (Fintech · AI) with three tabs:
  - *Deals* — the radar table (sector, round, amount, investors, UK-nexus tag in "why")
  - *Market pulse* — auto-computed trends board + twice-weekly pulse notes (market diary)
  - *Theses* — quality-bar investment theses
- **Reads** (PAUSED by default since v10.6) — the reading room: twice-weekly (Tue+Fri) long-form briefings + deep dives written by
  the `deep-read-briefing` routine to her "Daily VC Briefing" spec (five domains — fintech,
  healthtech, European VC, AI/deeptech, macro — TL;DR, Worth Reading, Thesis Radar; Fridays add
  podcast picks + weekly thesis tracker). Cards mark read on open; pin to exempt from the 30-item
  cap; "Save to Notes" files a read permanently into Notes → Reference.
- **Assistant** — in-app Claude chat (optional; user's own API key, never synced)

### Dossiers (v9.6): read/edit vs create

Outreach and Deal Radar follow a two-surface pattern:

- **Forms create** — "New deal" / "Add contact" / "Log meeting" open the classic field modals.
  Row **pencil** buttons and the dossier's "Edit fields" button reopen them (escape hatch).
- **Dossiers read & edit** — clicking any row (radar deal, contact, meeting, This-week item,
  palette jump) opens a `modal.dossier`: big serif title, one-click **status chips**, a facts
  grid (dates/links), and full-width sections rendered through mdLite. Every section is
  **inline-editable**: click text → auto-sizing textarea → Enter/⌘Enter or blur saves,
  Escape reverts (and never closes the modal). Deal dossiers have **←/→ prev-next** over the
  current filter (keys ignored while typing) and a Watch toggle; contact dossiers embed the
  derived deals list + meetings timeline (per-meeting Affinity copy, chevron into the meeting
  dossier, prefilled "Log meeting"); meeting dossiers show shared/received deal columns and a
  prominent "Copy for Affinity". Editing a deal's "why" preserves its trailing `[nexus]` tag.
  Shared components live in UIKIT as `W.de` (edit/chips/sec/fact/date).

### Week calendar + timeline (v10.4 → v10.5 Outlook-grade)

The Week header carries a **Board / Calendar / Timeline** switch (`ui.weekMode`, persisted in
`workspace_ui_v1`). Board is unchanged; the other two are views over the same tasks.

- **Times live in the task title — no schema change.** `parseWhen(title)` (exposed on
  `W.views.week`) reads a leading time: `9:00 …`, `9:45–10:30 …`, `2pm …`, `9-11am …`, `9:00 to 10:00 …`.
  A weekday prefix (`Sun 11:00 …`) places the task on that day when its `day` field is empty —
  this is how weekend items appear (the Day field only offers Mon–Fri). Bare numbers ("2 intros")
  are never times; 1–6 without am/pm read as afternoon; no end time → 30-minute block.
  The calendar WRITES titles with `writeWhen()`: 24h, `am` appended to 1–6 so they read back
  correctly, start-only titles stay start-only when moved, any resize writes a range, weekend days
  get the `Sat`/`Sun` prefix and `day:null`.
- **Calendar (v10.5, modelled on Outlook / Google Calendar / FullCalendar defaults)**:
  Day / Work week / Week (`ui.calRange`; phones default to Day), Today + ‹ › (day-by-day in Day
  view), zoom − + (`ui.calZoom`, hour heights 36–100 px). Full 00:00–24:00 grid in its own scroller
  (`.wcal-y`, height fitted by `fitCal()`), opening at 7:30 like Outlook's work day (earlier items or
  a late "now" win), off-hours shaded, sticky day headers, "No time" row, "Anytime this week" strip,
  now-line + red time label. Overlaps sit side by side and widen into free columns (`layoutDay`).
  - Pointer engine (`calDown → calMove → calUp`, pointer events): drag block = move (any day/time,
    keeps the grab offset), top/bottom 7 px edges = resize (min 15 min), drag empty space = create,
    Alt/Ctrl/⌘ while dragging = copy, drag chips (No time / Anytime) onto the grid = schedule, drag a
    block onto the No time row = clear its time. 15-min snap, live time label on the ghost, 4 px
    mouse threshold, 380 ms long-press on touch (quick swipes still scroll; horizontal swipe in Day
    view changes day), edge auto-scroll only after moving toward that edge, Esc cancels.
  - Click = select + peek card (Done / Duplicate / Delete / Edit); double-click or Enter = full
    editor; click empty slot = 30-min quick-create popover (title, lane chips, More options →
    full modal). `CAL.popAtDown` (window-capture) stops the click that closes a card from creating.
  - Keyboard (calendar only, never while typing/in a modal): ↑↓ ±15 min, ⇧↑↓ change end, ←→ day,
    Del delete, ⌘/Ctrl+D duplicate, ⌘/Ctrl+Z undo (40-step stack; toasts also carry Undo),
    T today, 1/2/3 range (also Ctrl+Alt+1/2/3), +/− zoom, ←→ with nothing selected = period.
  - Every change goes through `commitCal()` → undo snapshot, `ENG.save`, `rrKeep()`, aria-live
    announcement. Drags re-find the task by id on drop and cancel if the view re-rendered mid-drag
    (sync pulls swap the state object).
- **Timeline**: one day top-to-bottom; defaults to today (or the next day with items). Live "Now"
  marker, `Now · x left` / `Up next · in x` badges, past items dimmed, "Free · x" gaps ≥ 30 min,
  untimed tasks below. A 60 s tick re-renders Calendar/Timeline (skipped while a modal/popover is
  open, mid-drag, while typing, or when the tab is hidden); `rrKeep()` preserves scroll.


### v10.6 — Outlook sync · Network · Repeats · Reminders · sync health

She asked (Oct 2026): Outlook meetings in the calendar automatically, regular work appearing on its
own, a loud sync-failure warning, daily load, 5-minute reminders, a compact phone header; Outreach
rethought because her meeting notes already live in Affinity; Deal Radar + Reads paused (Substack
does that job for her). NOT wanted: a Portfolio section, a Friday review/Will-update draft.

**The app never talks to Microsoft or Affinity.** Claude reads them (M365 connector
`outlook_calendar_search`; Affinity `query_notes` with `creator.id=237017993` = her) and writes into
the app with three commands via `window.__WS.applyCommand` in a browser tab (then
`__ws.eng.persistLocal(); __ws.eng.push()`):

- `calsync` `{weeks:["YYYY-MM-DD" (Mondays)…], events:[{oid, title, date, start:"HH:MM", end,
  allDay, location, organizer, kind:"internal"|"external"|"focus"|"meeting", tentative, mine, link,
  people:[…]}]}` → `tracker.events`. **Replace semantics per listed week**: anything in those weeks
  that wasn't sent is tombstoned (cancelled meetings disappear), so ALWAYS send every event of each
  listed week. id = `ol:`+hash(oid+date) (moved meetings update in place; without oid it falls back
  to title+date+start). Times are London wall-clock. Events older than 6 weeks retire. Skip
  declined/cancelled and free "busy" placeholders; her own planning blocks never go TO Outlook.
- `network_sync` `{meetings:[…], people:[…], steps:[…], interest:[…], remove:[ids]}` → `network.*`,
  upsert by id. Fields she sets in the app are NEVER overwritten by a sync (`NET_USER`):
  meetings `loggedManual, skipped`; people `snoozeUntil, cadenceUser, dismissed`; steps `done,
  doneAt, dismissed, taskId`; interest `dismissed`.
  - meeting `{id:"m:"+outlookId, date, time, title, person, firm, personId, logged:bool (an Affinity
    note exists for that person on/after the meeting date), link}` — external coffee/intro/catch-up
    meetings, last ~120 days + next 14.
  - person `{id:"p:"+slug, name, firm, role, email, focus (1 line from her latest note), lastMet,
    lastNote, meetings:n, cadenceDays (from "reconnect in N months" in her note, else 90),
    affinityUrl}`
  - step `{id:"s:"+hash(noteId+text), personId, person, firm, text, noteDate, due}` — from "Next
    steps"/action lines in her notes. interest `{id, company, firm, person, personId, level:
    "strong"|"interested"|"radar", detail, date}` — portfolio companies an investor asked about.
- `pref` `{key, value}` → synced `state.prefs` (LWW per key via `prefsMeta`). `paused` =
  `{radar:bool, reads:bool, network:bool}` (radar/reads default true) hides those sections on every
  device; Settings → Sections has a switch for each.
- **18 Oct 2026: she paused Network too** ("I can manage Affinity without adding it here"). Data is
  kept; the scheduled syncs are calendar-only and must NOT read Affinity unless she turns Network back on.

UI pieces:
- **Calendar/Timeline** draw Outlook events as read-only hatched blocks (slate; oxblood when
  external; dashed when tentative) — not draggable; click → peek with "Open in Outlook" + "Add as
  task". An event that is clearly one of her typed tasks (same day, overlapping, a shared word ≥3
  letters, same start or ≥50% overlap — `linkEvents`) is drawn ONCE, as the task, with a small
  calendar mark + "Also in Outlook" in its peek. Toolbar chip "Outlook · synced X ago".
- **Day load**: each day header shows hours booked (union of timed tasks + events, Done excluded)
  with a bar; > 8.5 h turns it red. Timeline summary repeats it.
- **Repeats** (task editor select): weekly, every 2 weeks, monthly nth/last weekday, quarterly nth
  weekday. Rules in `tracker.recurring`; instances materialise only for this week … +8 weeks with
  deterministic ids `r:<rule>:<week>` (two devices merge into one; a deleted instance stays deleted;
  skipped when the same title/rule already exists that week). New rules start NEXT week.
- **Reminders** (calendar bell / Settings → Reminders; per device, `settings.reminders`): 30 s
  checker, fires 0–5 min before any timed task or event — system notification if allowed, else toast.
- **Sync banner**: a red bar on every view when the Gist push/pull fails (401/403 token rejected,
  404 Gist missing, other) with Retry + Open Settings. Grey dot alone was too quiet.
- **Phone**: in Calendar/Timeline the Week header collapses to title + round "+" and one row of
  week switch + icon-only mode switch.
- **Network view** — tabs To do / People / Portfolio interest. To do = 4 KPIs (meetings in 30 days,
  % with an Affinity note, open follow-ups, reconnects due) and four cards: *Needs a note* (past
  meetings with no Affinity note → Outlook / Skip / Logged), *Follow-ups* (next steps from her notes →
  tick, Add to week, dismiss), *Reconnect* (lastMet + cadence due within 14 days → Snooze 30 d / Add
  to week), *Coming up* (next 14 days with "last time" context). People = searchable table + popover
  (cadence select, interests, steps, Affinity link, hide). Portfolio interest = grouped by company
  with level chips + copy. Header links to https://octopusvc.affinity.co.

**Upgrade note:** devices still on ≤v10.5 drop the new keys when they merge and push. After any
schema bump, hard-refresh EVERY device (phone included) before relying on sync.

### v12.4 — Apple's type; the serif is gone (READ BEFORE TOUCHING FONTS)

v12.2's serif titles (Fraunces) were live for about ten minutes. Her verdict, by voice: **"I don't like
the fonts you have used… I like something polished and classy. This is the opposite of it. Think what
fonts Apple would use. Look at the Apple website."** So:
- **San Francisco everywhere.** `--font-ui` and `--font-serif` both start with
  `-apple-system, BlinkMacSystemFont, "SF Pro Text"/"SF Pro Display"` — on her Mac and iPhone that is
  SF Pro, supplied by the system, so nothing is embedded or fetched. (SF Pro cannot be redistributed,
  which is another reason not to embed it.) Other devices fall back to their own system sans.
- **apple.com's habits, read from its stylesheets:** headlines in SF Pro Display at weight 600 with
  tracking close to zero and tight leading; body in SF Pro Text, regular, slight negative tracking;
  near-black ink. Here: view title 30/600, note title 32/600, note h1–h3 26/21/17 at 600, body 16 with
  `-.011em`; one weight ladder across the app (400 text · 500 controls and card titles · 600 emphasis).
- The embedded Fraunces `@font-face` is removed (file back to ≈803 KB). **Do not reintroduce a serif,
  a display face or any embedded webfont without asking her.** Her taste in type: Apple.
- The v12.2 sidebar fade and everything in v12.3 are unchanged.
- Could not be checked in the build session: how SF itself renders (the test machine has no SF; its
  screenshots show a Linux fallback). Layout, wrapping and all 88 checks were verified with that fallback.

### v12.3 — the personal touches ("more premium, more me")

On the call of 19 Dec 2026 she asked what would make the app feel like hers, was offered a list, and
picked these eight (she pasted the list into the chat). She turned down one: switchable colour "moods".
Earlier she had refused extras like a focus timer and habits; these are different because she chose
each one. Do not add more of this kind without asking.

1. **Sidebar day line** — `div.sb-day` under the logo row, filled by `dayLine()` in the shell (on every
   `updateNav()` and once a minute). Morning: date + what is on now / first up; afternoon: now / next;
   evening: "Winding down · N done today"; late: "That's the day". Reads today's tasks through
   `W.views.week.parseWhen`; writes nothing. Hidden when the sidebar is collapsed.
2. **Quick-jump** — `⌘J` (Ctrl+J): the palette in a notes-only mode (`openPalette("jump")`,
   `jumpItems()`, `W.palette.jump()`). Empty query lists the 12 most recently edited notes; typing
   fuzzy-matches titles first, then text. Also a palette action and a row in the "?" sheet.
3. **Calendar "now"** — the event containing the current minute gets `.wcal-ev.now` (set where the
   now-line is added) and a soft lane-coloured glow; today's column and header carry a faint accent wash.
4. **Tick-off** — `.task-card.checking` plays `tick-settle` (a small squeeze, green that settles back to
   white) and a ring on the checkbox (`tick-ring`). CSS only.
5. **Section icons** — `section.icon` (emoji), picked from the section menu ("Add icon" →
   `secIconPicker`, the same emoji list as page icons). Shown on the tab instead of the colour dot, on
   the cover, and in quick-jump. Page icons already existed (`page.icon`).
6. **Section covers** — `section.cover` = `wash` (default) | `dots` | `grid` | `lines` | `waves` | `none`,
   picked in the section menu. `updateSecCover()` fills `div.sec-cover.sec-banner` at the top of the
   pages pane: icon, section name in Fraunces, page count, on the pattern in the section's colour.
   Both fields live on the section inside its notebook object, so they sync with the notebook.
7. **Clean writing view** — after six keystrokes in a note (`calmTick()` in `onInput`), `body.calm`
   fades the sidebar, tabs and page list to nothing and the toolbar to 22%; nothing moves, so the text
   stays where it is. Any mouse movement, click or Esc brings it all back (`calmOff()`). CSS is scoped
   with `:has(.ed-canvas :focus)`, so it can only apply while a note has the cursor. Desktop only.
   Pref `calmWrite` (default on); palette action "Clean writing view: turn off/on".
8. **Hairline figures** — three figures from **Hairline** by Lucas Marques (MIT,
   github.com/lucasmarkes/hairline, npm `@lucasmarkes/hairline` 0.5.1), bundled unmodified with
   esbuild into one ≈25 KB script block at the end of the file (global `__HL`): `loupe` on a blank
   note page (`.hl-blank`, desktop; a click on it still starts a container there and it hides once
   the page has text), `riffle` when no page is selected, `plot` on an empty week. `W.mountFigs()`
   mounts any `.hl-fig[data-hl]` and destroys figures whose element has gone. Colours come from six
   `--hairline-*` variables set on `.hl-fig` (the lit line is the section colour). No network, no
   storage. To add a figure, re-bundle with it exported and add a host element.

File size is now ≈891 KB (font ≈90 KB, figures ≈25 KB).

**Tested** (real Chromium, Playwright): 18 checks for these eight (day line morning and evening,
quick-jump list / three letters / Enter, the normal palette unchanged, cover default and pattern change
saved, section icon on tab and cover, typing fades the chrome and the mouse restores it, the blank-page
figure draws, reacts to the pointer and steps aside, the lit calendar block, the tick animation, the
empty-week figure) + the 40 Notes-canvas checks + the 30 general checks, no page errors; live v12.1 →
v12.3 upgrade simulated with byte-identical stored data. NOT exercised: Safari (the clean writing view
and section-menu styling use `:has()` and `color-mix()`, both fine in current Safari but unverified
here), a real trackpad, real phones, live Gist sync of the new section fields.

### v12.2 — frosted lilac sidebar and a display typeface

Both asked for by voice, 19 Dec 2026:
- **Sidebar**: "make the left sidebar frosted, more premium, maybe a light purple" → she chose the fade:
  lilac at the top melting into pale blue at the bottom (`[data-rail=study] aside#sidebar`, light and
  dark). Search field, the selected row and the icon tiles are translucent white "glass"; Quick note is
  a violet→blue gradient. The other rail setting ("White") is untouched; Settings now labels the two
  "Lilac fade" / "White".
- **Fonts (SUPERSEDED by v12.4 — she disliked this)**: "can we play around with the fonts… surprise me" → **Fraunces** (SIL OFL 1.1, The Fraunces
  Project Authors) for page titles, note titles, note headings (h1–h3), the calendar range title, the
  sidebar name, dialog titles and empty-state headings. Body text, controls, chips and numbers stay in
  the system sans. `--font-serif` now resolves to Fraunces.
- **The font is embedded**, not linked: one `@font-face` with a base64 woff2 (latin subset, weight and
  optical-size axes, ≈67 KB, ≈90 KB in the file) at the top of the v12.2 CSS. The app still makes no
  network request, so the offline rule holds; the file grew from ≈756 KB to ≈851 KB. To change the
  typeface, swap that one `@font-face` and the `--font-serif` line. Characters outside the latin subset
  fall back to the system serif.

### v12.1 — colour kept (READ THIS BEFORE RESTYLING ANYTHING)

v12.0 went live for a few minutes. On seeing the before/after pictures she wrote: **"I like the before
version better — I like colours."** So:
- The look is the **v11 Clarity Plus** look again, exactly: tinted lanes with coloured headers, solid
  coloured section tabs, identity tiles in the sidebar, time/status/day pills, the blue Quick note,
  the green progress bar and ring, the hint lines. Her taste, stated three times now: white ground,
  colourful, OneNote-like. **Do not grey the app out or "quieten" colour again without asking her.**
- The appended `v12` CSS block was cut down to what takes no colour away: the Notes container chrome
  (frames and handles pick up the section colour), dialogs/toasts without the bounce, a neutral scrim
  and solid dialog panels, AA-legible `--text-4`, the lane-hover and title-covering fixes, 44 px phone
  toolbar buttons, the "Edited…" meta line, and hiding the AI bar until a key exists.
- Everything in the "Notes: every block is a container" section below is unchanged and is the part of
  v12 she asked for.
- The full "quiet instrument" stylesheet is not in the app any more; the direction notes below are kept
  only as a record of what was tried and rejected.

### v12 — Notes as a true OneNote canvas (kept) and the "quiet instrument" restyle (REJECTED, see v12.1)

Two pieces of feedback on v11.2, both hers:
1. "It's still not right. The main text box should also be something that I can move around, the way
   it's in OneNote… this feels like a very sloppy build." v11.1/v11.2 had kept ONE fixed main text area
   and bolted boxes onto it. That is not OneNote's model. **In OneNote every block of notes is a
   container, all equal.** Now so is ours.
2. "Look at the current design, the text, the animations, the colours… from the lens of a senior
   designer and redesign the whole thing: smoother, richer, less AI." She also pointed at design skill
   repos (wondelai/skills, Unslop, Hallmark, Astryx, Hairline, 21st.dev). None can be installed into a
   single offline file; their frameworks (Refactoring UI, web typography, Nielsen/Norman heuristics,
   microinteractions, HIG) were applied by hand as an audit, and this release is that audit carried out.

#### Notes: every block is a container (v11.3, shipped inside v12)

- **The main text is a container too.** `mainBox()` wraps the main `.editor` in `.nb.nb-main` with the
  same top bar (`.nb-grip`) and right-edge handle (`.nb-rz`) as every box. It has no ×.
- **Docked / undocked.** Until it is dragged it is *docked*: in flow under the title, inside
  `.nb-slot` (`display:contents`) in `.ed-page`. Dragging its bar lifts it onto the canvas
  (`placeMain()` moves the element under `.ed-canvas`) and `page.m = {x, y, w, a}` records where.
  `page.m.w` without `a` = a fixed width (she dragged the edge); with `a:1` = hug the text up to `w`.
  `page.html` is still its content, so sync, search, export and every older build read it unchanged.
  Phones and print always show it docked (`mainDocked()` is true when `!canBox()`).
- **Containers hug their text** (`.nb.auto`: `width:max-content` up to a max). This includes the main
  text, so on a page of short lines a table or callout is as wide as the longest line, not the pane.
- **Growing pushes down** (`pushBelow`, fed by one ResizeObserver in `watchBoxes()`): when a container
  gets taller, containers under it move down by what is needed, cascading; boxes that sit over the
  container below the cursor move by the growth. Pushed boxes animate (`.nb.pushed`, 160 ms). Nothing
  is pulled back up when text is deleted.
- **Clicks.** Blank page anywhere → a new container there (`canvasClick`, `marginClick`,
  `bodyEmptyClick`); within ~30 px under a container → carry on in that container. A drop on blank page
  makes a container at the drop point (`caretForDrop`). New containers max out at 640 px (≈66
  characters a line).
- An empty page shows "Click anywhere and start typing" (`.ed-canvas.blank`, CSS only, desktop).
- `duplicatePage` copies `m` and each box's `a`.
- NOT done, on purpose or for time: moves/resizes/pushes are not on ⌘Z; containers cannot be moved by
  keyboard; no merge-by-dropping one container on another; the six rarely used toolbar buttons were not
  folded into "⋯".

#### The visual layer — one appended block, `v12 — QUIET INSTRUMENT` (after the v11 block)

Rules of the direction; keep to them when adding anything:
- **One accent** (blue) for selection, focus, links, "now". Lane and section colours are identity
  marks only: a dot, a 2 px edge, the calendar tint. Never a panel fill. (She wanted "slightly
  colourful": the marks and the calendar keep that.)
- **Depth is hairlines.** `--shadow-card` is a 1 px ring; real shadows only on popovers, modals and
  things being dragged. No glass: `.modal/.palette/.toast/.pop` are solid; the scrim is neutral, no blur.
- **Radii** 4 / 6 / 8 / 10 / 14 (`--r-xs…xl`). **Controls** 32 (header) · 36 (rail, inputs) · 28 (editor).
- **Type**: view title 24/700, note title 28/700, card titles 14/500; small labels are sentence case
  12/500, capitals only on day labels. `--text-4` is now AA-legible (#6B7280 / dark #868C98).
- **Motion**: one curve `cubic-bezier(.2,.8,.2,1)` (the old spring/glide variables point at it), three
  durations 100/160/220 ms, no overshoot on chrome. The only pop left is the tick on completing a task.
- **Say it once**: the progress ring, the shimmer, the permanent hint lines, the "To Do"/"Done" chips,
  the day chip under its own day heading, the clock icon in the time chip and the "Created" stamp are
  hidden by CSS (all still in the DOM). The AI bar is hidden until a key exists (`.ed-ai.nokey`).
- Board lanes are plain columns (`.lanes` grid: 4 × minmax(264px, 360px), left-aligned with the header).
- Fixed along the way: hovering a lane no longer reveals every card's action buttons; the action
  cluster no longer sits on top of the title; the shortcuts sheet hides paused sections; no sticky
  tooltips on touch; phone toolbar buttons are 44 px.
- Words: "Notes" (week header) → "Day notes"; "Sync off" → "Sync not set up"; "Created… • Updated…" →
  "Edited…" (created date is the tooltip).

Audit items deliberately left for a later pass: new-task form behind "More", first-use tips as toasts,
full type-scale clean-up of every x.5 px size, Settings title alignment, phone calendar header height,
error-message rewrites. The full audit lived at `/home/claude/work/fork/AUDIT.md` in the build session.

**Tested** (real Chromium, Playwright): 40 Notes-canvas checks (everything in v11.2's list plus: main
text moved by its bar, resized by its edge, still saving as page text afterwards, position kept across
a re-render, blank space it left behaves as page, growth pushes the container below and leaves the one
beside, drop on blank page, phone shows a moved main text normally) + 30 general checks, no page
errors; live v11.2 → v12 upgrade simulated with byte-identical stored data; all views screenshotted
light/dark at 1440 and 390. NOT exercised: live Gist sync, a real Mac trackpad, Safari, real phones.

### v11.2 — click anywhere for a text box; the page always runs on to the right

v11.1 went live and she called it clunky within minutes: "it still has the regular text box… if I
click on any point it should automatically give me a text box like in OneNote, which does not happen.
I have to click somewhere and then click on the text box icon and it moves to the right." Cause: her
pages are full width (the default), so in v11.1 there was no blank page to click — the main text filled
the pane, and only the toolbar button made a box, far off to the right. v11.1's tests had only clicked
*outside* the text column. Lesson: test on a full-width page, which is what she actually uses.

**What changed (all ≥768 px, never on board pages or phones — `canBox()`):**
- **The canvas is always wider than the window.** `sizeCanvas()` adds `.wide`, sets `--vw` (the visible
  width) and a `min-width` of the visible width + ~60% (or past the furthest box). A new wrapper
  `.ed-hold` (canvas › hold › `.ed-page`) is `--vw` wide, so the main text lays out exactly as before
  (full, wide or centred) while blank page continues to its right. `watchCanvas()` (ResizeObserver on
  `.ed-scroll`) keeps `--vw` right when panes are hidden or resized.
- **Click an empty point → box at that point** (`bodyEmptyClick`, a `click` listener on the main
  editor). "Empty" = more than `BOX_GAP_X` (72 px) to the right of where the text on that visual line
  ends, or more than `BOX_GAP_Y` (30 px) below the last block. Only plain lines qualify (p, headings,
  list items, checklist lines); tables, callouts, code, quotes and toggles never spawn a box. It runs
  on `click` with a collapsed selection, so a drag that selects text is untouched. A click just past a
  line's end (within 72 px) is still an ordinary caret click. `marginClick` and `canvasClick` apply the
  same below-the-text rule; the old double-click-to-pad-blank-lines now only exists on phones.
- **Boxes hug their text**: new boxes carry `a:1` (auto) and render `.nb.auto` — `width:max-content`
  up to `max-width: b.w`, so a box starts small and grows as she types, then wraps. Dragging the right
  edge deletes `a` and fixes the width. Boxes saved by v11.1 (no `a`) keep their fixed width.
- **Toolbar "Text box"** now drops the box in view (under the text if its end is visible, else top
  right of the view) and nothing scrolls.
- **`axisLock`** (non-passive `wheel` on `.ed-scroll`): a mostly-vertical trackpad swipe no longer
  drifts the page sideways; mostly-horizontal swipes are left to the browser. Skipped for line-mode
  wheels, modifier keys, and when the pointer is over something that scrolls vertically itself.

**Known limits**: a box sits on top of the page; if the main text later grows underneath, text and box
can overlap (as in OneNote) — drag the box clear. The main text is still one flowing column, not a
movable container.

**Tested** (real Chromium, Playwright, full-width page): 32 box checks (click beside a heading,
checklist line and blank line; just-past-the-end caret click; clicks on text, table, callout, checkbox;
drag-select; below the text; scroll right and click; toolbar button; hug/grow/wrap; move; resize;
paste cells, drop a picture, undo inside a box; main text still saving; delete + Undo; search;
re-render keeps boxes and both scroll positions; window resize; centred page; 1,500-paragraph page;
straight vertical scrolling; phone layout) + the 30 general checks, no page errors; all views
screenshotted light/dark, desktop/phone. NOT exercised: live Gist sync, a real Mac trackpad, Safari,
a real iPhone/iPad.

### v11.1 — OneNote-style page: text boxes anywhere, in the normal page

Her words: "I don't want it as a separate free form. I want it all in one… just like OneNote", "add
multiple sections in the same page by scrolling right, and move them around", "smooth… works well with
all the text I'm adding". So a normal note page is now also a canvas.

**Model** (travels with the page object through sync; nothing migrated, old pages untouched):
- `page.html` — the main text, exactly as before.
- `page.boxes = [{id, x, y, w, html}]` — extra text boxes; `x/y` are px from the canvas origin, height is
  automatic. Absent or empty = a page that behaves exactly like v11.0.
- `page.cw`, `page.cx` — width and left offset of the main column, frozen by `pinMain()` the moment the
  first box is added, so the main text never reflows or jumps when the page grows sideways.

**DOM**: `.ed-scroll` (scrolls both ways) › `.ed-canvas` (`.has-boxes` when there are boxes) ›
`.ed-page` (title + main `.editor`) and one `.nb` per box (`.nb-grip` move handle, `.nb-x` delete,
`.nb-rz` right-edge resize, `div.editor.nb-body`).

**How one editor serves many bodies**: every `.nb-body` is bound with the same `bindBody()` as the main
text. On `focusin`, `activateBody(el, box)` re-points the module-level `bodyEl`/`curBox`, so the
toolbar, slash menu, paste, drop, tables, checklists and undo all act on whichever box has the caret.
`curHtml()/setCurHtml()` read/write the right store; the undo stack is keyed by `udKey()` (page id, or
page id + box id). Anything that needs the whole page's text uses `fullHtml(page)` (word count, page
list snippet, in-page and global search, copy as Markdown/plain, AI context). If you add a feature that
reads `page.html` for content, ask whether it should be `fullHtml(page)`.

**Making and handling boxes**
- Click empty space to the right of the text (`marginClick` → `boxAtPoint`) or on bare canvas
  (`canvasClick`): a box appears with the caret in it. Toolbar "Text box" (`.tb-boxbtn` →
  `addBoxBeside()`) puts one to the right of everything. API: `W.views.notes.addBox(x,y,w)`.
- Left empty, a box removes itself on blur (`boxBlur`), with no undo entry. The × removes a box with
  an Undo toast (`removeBox`).
- Drag the top grip to move, the right edge to resize (`boxDrag`; the page auto-scrolls near an edge).
- `sizeCanvas()` grows the canvas right and down past the furthest box so there is always room to
  click; it sets `--cw`/`--ml` on the canvas.
- Drops go to the box under the pointer (`bindDrop(canvasEl)`, `caretForDrop`).
- Scroll memory now keeps the sideways position too (`l` beside `t` in `workspace_notes_scroll_v1`).
- `duplicatePage` copies `boxes`, `cw`, `cx`.
- Phones (<768 px): boxes are listed under the main text, fully editable; new boxes are made on a wider
  screen (`addBox` returns null, the toolbar button is hidden). Print lays boxes out in flow.
- Board-mode pages are unchanged and never get boxes.

**Known limits**: boxes can overlap each other (as in OneNote); sync is still whole-page
last-writer-wins, so two devices editing different boxes of the same page at once keep only the later
save. Anything else that reads `page.html` directly (grep for it before relying on a feature) sees only
the main text; `slimImages()` (storage saver) was extended to walk boxes too.

**Tested** (real Chromium, Playwright): 22 box checks — click-to-create beside text and on bare canvas,
typing stored in the box not the main text, main column width/position unchanged (full-width and
centred pages), bold + checklist from the toolbar inside a box, TSV paste → table in the box, undo
inside a box, main text still saving afterwards, toolbar button, move, resize, empty box vanishing,
delete + Undo, image dropped on a box, search and word count including boxes, re-render keeping boxes
and both scroll positions, pages without boxes unchanged, a 1,500-paragraph page (render and typing
stay fast), phone list layout — plus the 29 v11.0 checks re-run, no page errors. NOT exercised: live
Gist sync between devices, a real iPhone/iPad, Safari.

### v11 — "Clarity Plus" (Dec 2026): new look, section tabs, easier capture

She asked for the app to look premium (white ground, a little colour, Apple-like, easy to read), to
keep every existing function, and for Notes to be as easy to drop things into as OneNote. NOT wanted:
a Home dashboard, focus timer or habit tracker (offered, declined — "I want what I have, beautifully built").

**Visual layer** — one appended CSS block, `v11 CLARITY PLUS`, at the end of the main `<style>`. It
re-points the v10 tokens (`:root` + `[data-theme=dark]`) and restyles components; every selector,
aria-label and API is unchanged. Know this before touching styles:
- White content, soft-grey rail, ink text, blue accent `#2563EB`; dark theme is neutral graphite.
- `--font-serif` now resolves to the system display sans (headings are heavy + tight); still no
  external fonts.
- The six `--jl-*` jewel tokens were re-hued (navy→blue, plum→violet, brass→coral, green, oxblood→rose,
  slate→teal), so lanes, chips and table header styles recolour with no rule changes.
- The sidebar is light in both `data-rail` values (Settings labels: "Soft grey" / "White"); nav icons sit
  on identity tiles keyed by `data-view` (`--tile`, `--tile-i`).
- Calendar blocks are solid lane tints (no left bar); Outlook events are white with a teal ring.
- Version marker `data-app` + About card (now `12.4`).

**Notes**
- **Section tabs** (≥768 px): `.notes.np-tabs` puts `.np-sections` in a top row as OneNote-style
  coloured tabs; `applyPaneW()` uses two columns (pages + editor) at those widths. Each tab carries
  `--sec-c` (its colour) and `--sec-on` (`secOn()` picks dark or white text for contrast); the root
  carries the current section's pair. Phones keep the drill-down. `SECTION_PALETTE` was refreshed
  (same order of hues; a section with a stored `color` is untouched).
- **Quick note** — sidebar button, `⌥N` from any view, palette entry, phone FAB (`.qn-fab`).
  `W.shell.quickNote()` → `W.views.notes.quickNote()`: creates/reuses a "Quick notes" section, makes a
  page titled `Note — Wed 16 Dec, 11:20`, focuses the body (`qnPending` covers the async view swap).
- **Write where you click** (`marginClick`): click the blank page area beside a line → caret on that
  line; click below the last line → new line at the end; double-click further down → blank lines are
  padded to the click.
- **Drop anything** (`bindDrop`/`onDrop`/`dropFiles`): several images at once; `.txt/.md/.csv/.tsv`
  files (CSV/TSV become tables via `gridToTable`); text, links and formatted content dragged from
  other apps (sanitised through `cleanRichHtml`/`cleanPaste`). Unsupported files are named in a toast.
- **Paste**: Excel/Word put a picture of the cells on the clipboard beside the HTML — the HTML now
  wins, so cells arrive as a table (before: an image). Tab-separated text → table (`tsvTable`); a bare
  URL → a link (wraps the selection if there is one); several pictures paste together.
- **Freeform boards** (existing `page.mode==="board"` pages): a plain click on empty canvas with the
  Select tool starts a text box there (`quickText`); left empty it disappears without an undo entry;
  Esc leaves a text box; empty text items are dropped on load. (A separate "New freeform page" button
  was built and then removed in v11.1 — she wants one kind of page, see below.)
- Toolbar: glyph buttons replaced with sprite icons (`list-ul`, `list-ol`, `checklist`, `toggle`,
  `callout`, `hash`, `clear`, `page-link`, `para`, `bolt` added); it wraps on ≥1100 px so no tool is
  hidden off-screen. The editor body/title no longer draw a focus ring.

**Week**
- Board cards show the parsed time as a chip (`.t-when`) and the title without it; the task's stored
  title (and the card's aria-label) are unchanged — times still live in the title.
- Phone: the `+` button is always in the title row; the action row scrolls sideways; hover-only card
  buttons are hidden on touch (tap the card to edit or delete).

**Tested** (real Chromium, Playwright; 31 checks): time chip, check-off, task modal, calendar drag +
undo + peek, quick note (button + ⌥N), tabs, margin/below/double-click writing, image/CSV/link/HTML
drops, Excel/TSV/URL/picture/Markdown pastes, scroll kept across re-render, hide panes, focus mode,
new section, palette entry, freeform click-to-type; screenshots of every view light/dark at 1440 and
390 px. NOT exercised: the live Gist sync, a real iPhone/iPad, and the handbook's jsdom suites
(they are not in this repo).

### v10.6.1 — Notes keeps your place

Bug: switching apps/tabs and coming back threw the open note back to the top. Cause: the focus
auto-pull (`focusPull` → `pull` → `applyRemote` → `rerender`) rebuilds the whole view, and
`renderEditorContent()` ended with `edScrollEl.scrollTop=0`. Fix (NOTES module, `sc*` helpers):
the editor's scroll position is remembered for the open page (`scTrack` on scroll) and put back by
`scApply()` whenever the SAME page is rendered again — sync/focus pulls, `W.render()`, leaving Notes
and returning, and a reload. Opening a DIFFERENT page still starts at the top. After a restore the
position is re-asserted for up to 1.2 s (late images change the height) and released on the first
user input (`scRelease`). Stored device-locally in `workspace_notes_scroll_v1` (`{id,t}`), flushed on
`visibilitychange`→hidden and `pagehide`; never in the synced state. The section and page lists keep
their scroll across full re-renders too (in memory only). Test: real Chromium — scroll the editor,
then dispatch `focus` with a stubbed Gist GET, call `eng.pull()`, `W.render()`, reload; assert
`.ed-scroll.scrollTop` is unchanged, and 0 after opening another page.
Not changed: a reload still opens on Week (`ui.view` is not persisted), and a re-render still drops
the caret/selection in the editor.

## Architecture

- **One file.** All CSS/JS modules inline in `index.html` (~540 KB). Deploy = replace the file in this repo
  (drag-drop upload on github.com → commit) → GitHub Pages updates → hard-refresh devices (⌘⇧R).
- **Modules** (in order): CORE (state/sync/inbox engine) → UIKIT (h(), popovers, modals, menus) →
  XLSX (dependency-free .xlsx writer) → THEME/STORE → SHELL (nav) → PALETTE (⌘K) → views
  (WEEK, NOTES incl. editor, OUTREACH, RADAR, ASSISTANT, SETTINGS) → BOARD engine → boot.
- **No build step, no dependencies, ES5-style code.** Test rig: jsdom (see Testing).

### v10 "Atelier" design system (visual layer only — zero behavioural change)

The v10 redesign rebuilt the CSS foundations to Apple-grade materials while keeping every
selector, aria-label and API stable. Know these before touching styles:

- **Tokens** (`:root` + `[data-theme=dark]`): glass recipes `--glass-chrome/panel/overlay` +
  `--glass-blur(-lg)`; top-edge highlights `--hl`, `--hl-soft` (the "lit from above" tell, used
  as `inset 0 1px 0`); elevated overlay surface `--bg-elevated` (lighter than surfaces in dark);
  5-step shadow ramp `--shadow-xs…xl` with legacy aliases (`--shadow-card`,
  `--shadow-card-hover`, `--shadow-popover`, `--shadow-modal`) that all views still read;
  radii scale r-xs 5 → r-xl 18 (modals 18, cards 12, controls 8); easings add `--ease-spring`
  (subtle overshoot) and `--ease-glide`. Serif stack leads with Iowan Old Style (macOS-shipped;
  NO external fonts — offline integrity). Version marker: `<html data-app="10.0">` (used for
  live-deploy verification) + the About card string.
- **Glass surfaces** (backdrop-filter budget — keep bounded): sidebar rail gradient, view
  headers, editor/board toolbars, sticky table headers (`.ot-hd`, `.rd-hd`), palette, modals,
  popovers, toasts, tabbar, assistant composer. Never put filters on rows.
- **Segmented control** (`W.segmented`, UIKIT): same API; now renders a decorative
  `span.seg-thumb` that slides via transform (positioned with offsetLeft/Width on rAF + click).
  When unmeasured (jsdom, first paint) the `.seg` lacks `[data-thumb]` and a CSS fallback paints
  the pressed button directly — aria-pressed remains the truth, tests unaffected.
- **Sidebar indicator** (SHELL): `span.sb-ind` inside `.sb-nav`; `updateNav()` positions it via
  `--ind-y` and sets `[data-ind]`; without measurement (jsdom) the static `.sb-item.active`
  fallback rule applies.
- **Staggered entrance** (SHELL render): `#view` gets `.view-enter` for 600 ms ONLY when the
  view actually changes (never on same-view re-renders — protects editor/typing paths); CSS
  `rise-in` rules are all scoped under `#view.view-enter`. Reduced-motion kills them.
- **Week large-title condensation**: pure-CSS scroll-driven (`animation-timeline: scroll()`)
  behind `@supports` — Chrome-only enhancement, inert elsewhere and in jsdom.
- Embedded inputs inside composite fields (palette head, rd-search, composer, cmp-box, ai-row)
  explicitly kill their own focus box-shadow — the container carries the ring.

## Data & sync model

- State lives in `localStorage` (`workspace_state_v3`) and mirrors to a **private GitHub Gist**
  (`workspace.json`; token + Gist ID in Settings → Sync, stored only in each browser).
- **Merge**: per-record LWW by `updated` timestamp (`mergeCollection`); deletes are tombstones
  (`deleted:true`) pruned after 45 days; first sync on a fresh device ADOPTS the cloud (no merge).
- Auto-push ~1.5 s after edits; auto-pull on open and when the tab regains focus.
- **State schema** (collections all follow `{id, updated, deleted?}`):
  `notes.notebooks[{sections[]}]`, `notes.pages[]` (order field = manual sort),
  `tracker.tasks[]`, `tracker.dayNotes{}`, `outreach.companies[]`,
  `outreach.contacts[]` (incl. `summary`, `dealsShared`, `dealsReceived`),
  `radar.deals[]`, `radar.theses[]`, `radar.pulses[]` (capped at 60 live),
  `reads.items[]` (briefings/deep dives; 30 live unpinned cap; `readAt`, `pinned`, `kind`),
  `ai.chats[]`, `processedInbox[]` (capped ~500).
  v10.6: `tracker.events[]` (Outlook, read-only), `tracker.recurring[]` (repeat rules),
  `tracker.calSyncedAt`, `network.{meetings,people,steps,interest}[]`, `network.syncedAt`,
  `prefs{}` + `prefsMeta{}` (map, LWW per key).
- **mdLite** (`CORE.mdLite`): converts markdown-ish plain text (### headings, - bullets, **bold**,
  links, ---) to app HTML. Used by applyCommand for note/thesis/pulse/read bodies; migrate() also
  repairs any legacy records that stored literal "### " markdown inside paragraphs.

## The inbox contract (how anything external writes in)

On every sync the app reads `inbox.json` from the same Gist: an array of commands
`{id:"unique", type:"…", …}`. Processed ids are remembered; unknown types are left for newer app versions.
Command types (see `applyCommand` in CORE):

- `task` {task, lane, day, company, week…}
- `contact` {name, firm, title, email…}
- `note` {title, content|html, section…}
- `complete_task` {match}
- `deal` {company, sector, round, amount, investors, announced, source, summary, why} — dedupes on company+round (enriches instead)
- `thesis` {title, content|html, tags[]} — dedupes on title
- `pulse` {title, content|html, date} — dedupes on title+date, cap 60 live
- `read` / `briefing` {title, content|html, date, kind:"briefing"|"deepdive", tags[]} — dedupes on
  title+date; cap 30 live unpinned (pinned exempt); markdown bodies rendered via mdLite
- `meeting` {name, firm, date, kind, dealsShared, dealsReceived, summary, notes} — dedupes on
  name+date; auto-links or creates the contact and advances its lastContactDate
- `calsync`, `network_sync`, `pref` — v10.6, see that section (normally applied via the browser)

Scheduled routines skip `inbox.json` and instead call `window.__WS.applyCommand(cmd)` directly in a
browser tab, then `window.__ws.eng.persistLocal(); window.__ws.eng.push();` — same contract, no token handling.

## Automations (Cowork scheduled tasks on the user's machine)

- **`uk-deal-radar-scan`** — Mon + Thu 08:00 local. Unified investor radar, built as a
  **multi-agent workflow**: a thin orchestrator (session default model) spawns four parallel
  SONNET gatherers via the Agent tool (Harmonic / PitchBook / press / Gmail newsletters), each
  returning strict compact JSON; the orchestrator merges + dedupes, does watchlist/warm-path/
  thesis-cohort enrichment, then one OPUS synthesis agent ranks deals, writes the pulse, applies
  the thesis quality bar and drafts the digest; finally the orchestrator pushes via the browser.
  Failure-isolated (a dead gatherer is skipped), context-isolated (700KB Harmonic dumps never
  reach the synthesis layer). Five sources:
  1. *Harmonic* (team instance — READ-ONLY on shared assets): natural-language discovery searches;
     net-new from team saved searches (UK/EU Pre-Seed Weekly 158263, UK Recently Raised Seed 157352,
     UK High-Qual Stealth 156637, High-Traction Seed B2B SaaS 154457, Strong-Founder UK B2B 144491);
     people signals (AI leaders in fintech 144493, operators who left unicorns 158268);
     writes ONLY to her list `urn:harmonic:company_watchlist:4fbc9646-c009-4f4e-8136-2ebb2eb189ed`.
     Gotchas: `get_saved_search_results` responses are huge (use net-new → `get_companies` with minimal
     field_groups); team search names can mislead — always gate by headcount/stage/geo.
  2. *PitchBook* fund sweep (PBIDs: Concept 226163-53, Crane 187432-21, Seedcamp 51064-84,
     LocalGlobe/Phoenix Court 148770-82, Playfair 55725-31, Ada 267524-47, SFC 60291-64,
     Episode 1 59900-77, Cherry 100624-51, Point Nine 52874-92).
  3. Press sweep (UKTN, Sifted, tech.eu, TechCrunch, EU-Startups, Finextra…).
  4. Gmail newsletter signals (Sifted, Fintech Brainfood, Venture Daily Digest, AI Inner Circle).
  5. Watchlist re-check (app "Watching" deals ↔ Harmonic list + PitchBook rounds).
  6. Team warm paths: `get_company_connections` on shortlisted deals — who at Octopus knows people
     there (team network ≈23.5k connections; never pull contact/correspondence fields).
  7. Thesis validation loop: each active thesis gets a "Thesis — … (auto)" Harmonic cohort list
     (created by the routine, owned by her); runs report cohort movement (raises/headcount) as
     strengthening/flat/weakening evidence in the pulse's "Thesis check".
  Pushes deals + one pulse note (+ thesis when the quality bar is met) into the app via the browser,
  then posts a ≤1-minute digest in chat. The pulse is holistic: alongside early-stage sections it
  carries "Big moves" (mega-rounds, exits/M&A, fund launches — partner-level awareness) and
  "The wider picture" (cross-sector/geopolitical/macro, investor-framed). Mega-deals stay out of
  the deals table except rare strategic UK/EU fintech-AI growth rounds (round:"Growth" — excluded
  from median stats automatically).
  Ad-hoc: any new chat can run "explore a thesis" interactively — natural-language search →
  gated market map → optional "(auto)" list; the Harmonic console is for visual deep-dives only.
- **`deep-read-briefing`** — Tue + Fri 08:00 local. Multi-agent deep-reading workflow built from her
  claude.ai "Daily VC Briefing" project spec: Sonnet gatherers (Tier-1 newsletters read in full —
  Fintech Brainfood, Sifted, Venture Daily Digest, EUVC; Tier-2 weeklies when present — Stratechery,
  Benedict Evans, Exponential View, The Generalist, Fintech Takes, Not Boring, The Diff, CB Insights;
  a 5-domain web sweep; Friday podcast scout) → one Opus writer produces the full briefing (British
  English, opinionated, five domains + TL;DR + Worth Reading + Thesis Radar, Friday podcast picks +
  weekly thesis tracker) plus a separate 600–1,000-word deep dive on the window's strongest signal →
  both pushed as `read` commands. Self-healing lookback from the latest read's date.
- **`wednesday-outreach-brief`** — Wed 08:00, outreach follow-up reminder (superseded by Network).
- v10.6: she paused Deal Radar + Reads — `uk-deal-radar-scan` and `deep-read-briefing` should be
  paused in Cowork → Scheduled on her Mac (Claude can't pause those local tasks from a cloud session).
- **Workspace calendar sync** (claude.ai scheduled tasks, need her computer/Chrome; calendar-only since 18 Oct — no Affinity) —
  Sun 17:45 + weekdays 08:40 London (two tasks: "Workspace calendar sync — Sunday evening" / "— weekday
  mornings"): reads Outlook (this week + next), then runs
  `calsync` in her Workspace tab (network_sync dropped while Network is paused). Read-only on Outlook, always.
- Runs are **stateless by design**: every run is a fresh session; all durable state lives in the app/Gist.

## VCT mandate (why deals carry a UK-nexus tag)

Qualifying investments need a **UK permanent establishment at time of investment** (not UK incorporation).
Post-Apr-2026 limits: gross assets ≤£30m pre-investment; £10m/yr, £24m lifetime (double for
knowledge-intensive); first risk-finance within ~7 yrs of first commercial sale (10 KIC).
Applied loosely at radar stage — every deal's "why" ends with `[HQ London]` / `[Berlin HQ; UK office]` /
`[no UK nexus yet — watch]` style tags.

## Monthly reviews (v10.1) — the archive compiles itself

Pulses cap at 60 live and reads at 30 unpinned, so the raw archive rotates. v10.1 makes the
durable record automatic: once a month has any pulses/reads/deals, the app compiles
"**<Month> <Year> — in review**" into **Notes → Reviews** (section auto-created; notes pages
are never capped, so these survive forever and are ⌘K-searchable).

- **Auto**: on boot, if last month has material and no review page exists, it compiles the
  structural record silently (deals table + "the ones that mattered" with nexus tags +
  condensed pulses + reads index + thesis movements) and toasts with an Open action.
  Idempotent — dedupes by title, never touches an existing page.
- **Manual**: Deal Radar → Market pulse → **Compile month** (recompile last month · this
  month so far · "Rewrite with AI" when an Assistant API key is set — Claude writes the
  editorial synthesis in British English: themes, thesis evolution, deals that mattered,
  watch-next-month; the structural record is appended below an `<hr>`). AI failure falls
  back to structural, never loses the page.
- Engine in CORE: `monthMaterial(ym)`, `compileMonth(ym,{ai,force})`, `autoRollup()`,
  `findRollup(ym)`, `rollupTitle(ym)`, `openRollup(page)` — all on `ENG`. Manual compile
  REPLACES page content (generated page — hand-edits belong elsewhere); auto never recompiles.
- `applyCommand` `note` now auto-creates a named section that doesn't exist yet (routine
  pushes land where aimed).

## Storage: images are the only real risk

Pasted images live as data-URLs inside page HTML — measured in the wild, two screenshot-heavy pages
held >1 MB of a 1.6 MB state. Mitigations (v9.5): paste-time downscale tightened (≤1200px, q0.8);
Settings → Data → **"Slim images"** re-compresses every embedded image (≤1100px, q0.72, skips
<60 KB images and anything that doesn't shrink ≥10%); a one-time warning toast fires when state
crosses 2.5 MB. `pull()` already handles Gist truncation (>1 MB files read via raw_url).
Assistant chats cap at 40 live (migrate tombstones the oldest).

**Chunked sync (v10.2).** Above ~900 KB serialized, the Gist API truncates file content and
forces a second fetch to `gist.githubusercontent.com` — blocked on many corporate proxies
(this silently broke pulls on the work laptop while pushes kept succeeding). Fix: `push()`
splits big states via `gistFilesFor()` — `workspace.json` becomes a tiny manifest
`{"__chunked":n}` and `workspace.json.partN` files carry ≤900 KB slices, so all sync traffic
stays on `api.github.com`. `pull()` assembles manifest+parts; a plain `workspace.json` is
read directly (parts then inert — stale parts are never deleted, just ignored). The legacy
truncated/raw_url path survives only for migration pulls. `syncNow()` no longer masks a
failed pull behind a successful push — it toasts an explicit warning. Migration order: a
device with WORKING sync must push once on v10.2 (creating the chunks) before a raw-blocked
device can pull.

## Scale guardrails (measured)

Six months of heavy use (≈350 deals + 60 pulses + 25 theses) ≈ **105 KB** of state — ~2% of the
localStorage budget and well inside comfortable Gist size. Guardrails: pulse cap (60 live),
processedInbox cap, 45-day tombstone prune, deals time-window filter (auto-defaults to 90 days past
60 deals). The one thing that genuinely eats space is pasting many images into notes (data URLs) —
prefer links/covers for heavy media.

## Testing (before every deploy)

1. Syntax: extract every `<script>` block, `new Function(src)` each.
2. jsdom suites (polyfill `matchMedia`, `ResizeObserver`, stub `fetch`, `runScripts:"dangerously"`):
   boot/seed, applyCommand types + dedupe, inbox, merge/prune, undo/redo, callout/code Enter+paste,
   tables, reorder, outreach fields, xlsx (unzip + openpyxl), radar (deals/pulse/thesis/trends math),
   dossiers (open from every row type, inline edit save/Escape, chips, prev/next keys, Affinity copy,
   nexus-tag preservation, Edit-fields escape hatch), volume stress. Editor selection APIs work in
   jsdom; `execCommand` does not (fallback paths cover it). NOTE: row click now opens the dossier —
   tests that need the form modal must click the row's pencil (`button[aria-label="Edit …"]`).
   v10 additions: version markers (`data-app`), token completeness both themes, legacy shadow
   aliases, seg-thumb decorative + aria truth, `.sb-ind` presence + static fallback rule,
   `rise-in` scoped only under `#view.view-enter`, contrast spot-checks on token hexes.
   Dossier deal-navigation arrow keys are bound to the modal box, not document — dispatch there.
   Deal dedupe enriches EMPTY fields only; processedInbox ids are recorded by processInbox (the
   inbox.json path), not by direct applyCommand calls.
   v10.4 additions: `parseWhen` cases (ranges, am/pm, weekday prefix, non-times), calendar column
   count incl. weekend-when-used, block positions, overlap columns (assert `data-ncol` — jsdom
   normalises `calc()` in inline styles), now-line position under a stubbed `Date`, slot-click
   prefill, timeline current/next/now ordering, mode persistence.
   v10.5 additions (real Chromium via playwright-core, `Date` stubbed to a fixed Monday): move
   across day+time, resize top/bottom/start-only, drag-create (incl. `6:00am` round-trip), click
   create + Esc, Alt-drag copy, ⌘Z, peek, keyboard nudges/resize/day/Delete, toast Undo, chip →
   grid, block → No time, overlap columns, Esc mid-drag, edge auto-scroll, dblclick editor, range
   + day nav + zoom, weekend prefix rewrite, persistence across reload; touch via CDP
   `Input.dispatchTouchEvent` (swipe scrolls, long-press drags, tap peeks, swipe changes day);
   regression: board lane drag + timeline chips.
   v10.6 (`e2e2.js`): calsync add / replace / moved-in-place / no-op, event↔task dedupe marks,
   all-day chip, events not draggable, event peek + Add as task, day load, timeline events, repeat
   options + materialise once + deleted stays deleted + 3rd-Friday/quarterly rules, reminder (call
   `W.views.week.checkReminders()` — don't wait on timers), network_sync + KPIs + sections + user
   ticks surviving re-sync, nav hides paused sections (check `offsetParent`, not `.hidden`),
   settings cards, 401 banner.
3. Real-browser visual pass when the sandbox allows: headless Chromium (playwright-core +
   `/opt/pw-browsers` binary) — screenshot every view light+dark+mobile and review.
4. After deploy: hard-refresh every device (each browser caches the old file).

## Handover ritual for a new chat/session

1. Clone this repo, read this file, read `index.html` selectively (grep module markers).
2. Never create a new Gist for the user (splits their cloud) — the app's Settings guard warns about this.
3. Routine changes: edit the scheduled task's prompt (Cowork → Scheduled), not the app.
4. Ship: updated `index.html` (and this handbook if the system changed) → user drag-drops to repo → verify live.

## v12.5 — the Apple pass (audit of apple.com and Liquid Glass, applied)

Her ask: "a thorough audit of how Apple designs its website — colours, Liquid Glass, animations, how sleek
and polished it looks — make a list of all of it and then implement it in mine." Everything lives in the
`v12.5` block at the end of `v12.css` plus one small JS patch (`syncTbH`). **Her colours and her Apple type
(v12.4) stay.** Do not grey the app again (see v12.1).

### The audit → what it became here
| What Apple does | Source | In the Workspace |
|---|---|---|
| Near-black text `#1d1d1f` on white, light grey fill `#f5f5f7`, grey secondary `#6e6e73`, hairlines ~8% black | apple.com stylesheets | `--text-1/2/3`, `--bg-app`, `--border-*` re-pointed; dark = true black ground, `#1c1c1e` surfaces, `#f5f5f7` text |
| One blue for action: buttons `#0071e3` (hover `#0077ed`, pressed `#006edb`), links `#06c`, dark links `#2997ff` | apple.com `.button`, `a` | `--accent*`; primary button (`.btn-ink`) is blue, not black; editor links blue, underline on hover only |
| Colour is vivid but confined to identity and status | apple.com / system palette | lanes and sections keep their colours, re-tuned to Apple's system hues (blue, indigo, orange, green, pink, teal) |
| Pill buttons (`border-radius:980px`), capsule controls, concentric corners (inner radius = outer − padding) | apple.com `.button`; WWDC25 "Get to know the new design system" | buttons, segmented controls, search fields, chips, toasts, selection bar are capsules; cards 16, lanes/calendar/panes 22, dialogs 26 |
| Liquid Glass is a functional layer for controls and navigation that floats above content; never used for content | Apple newsroom 9 Jun 2025; HIG Materials; "Adopting Liquid Glass" | glass (`--lg-*`: translucent tint + `saturate(180%) blur(20px)` + bright rim + soft float shadow) on: menus, command palette/quick-jump, toasts, selection bar, dialogs, Week header, Notes toolbar, phone tab bar, sidebar edge. Cards, notes, tables stay solid |
| Bars float; content scrolls beneath and shows through | HIG Materials | Notes toolbar is a floating glass bar (page scrolls under it, `--tbh` reserves the space); phone tab bar is a floating capsule; sidebar and page are two rounded panes on the grey ground |
| Soft, wide, low-contrast shadows instead of hard borders | apple.com tiles/modals | `--shadow-*` rewritten |
| Blue focus ring | apple.com `:focus` (`#0071e3`, `rgba(0,125,250,.6)`) | `:focus-visible` 2px blue; inputs get a 4px soft blue ring |
| Quiet motion: short colour fades; things that float arrive with a small scale and settle; controls give when pressed; reduced motion respected | apple.com transitions; WWDC25 "Meet Liquid Glass" | 200ms fades; `lg-sheet/lg-pop/lg-toast/lg-view` with `--ease-apple`; `:active` scale on buttons; all off under `prefers-reduced-motion` |

### Rules for the next person
- Glass only on things that float. If it holds her content, it is solid.
- `--tbh` is set by `syncTbH()` (toolbar height + 8) and only when the toolbar is `position:absolute`
  (desktop, not board mode). Anything that positions against the top of `.ed-scroll` must add `tbH()`.
- The desktop panes have 8px margins: do not write tests against absolute x positions.
- Not verifiable on the build machine: real San Francisco rendering, Safari's backdrop-filter, a real phone.

## v12.6 — a calm sidebar and a greeting (READ BEFORE ADDING ANY GRADIENT)

Her reaction to 12.5's lilac-fade sidebar: "too jazzy and not at all me… the purple and the shading and
the fading… make it more classy." A first 12.6 draft with light blooms behind glass was thrown away unseen.
- **No gradients, blooms or fades in the chrome.** Sidebar, Quick note, week progress bar, today column,
  default section banner (`.cv-wash`) are flat. The patterned covers she picks herself are untouched.
- Default rail (`data-rail=study`, Settings label "Aubergine") is one flat deep aubergine `#2E1A33`
  (dark theme `#22132A`): white type, plain line icons (no coloured tiles), quiet translucent pills, white
  Quick note. The "White" rail (`cream`) is plain white. Both are in Settings → sidebar style.
- Header: "Workspace" is replaced by a greeting that follows the clock (Good morning / afternoon / evening,
  "Up late" before 5, "Still here" after 22) over her name; set in `dayLine()` (`.sb-hello`, `.sb-who`).

## v12.7 — lavender ground, one aubergine anchor (supersedes the 12.6 sidebar; READ BEFORE CHANGING COLOUR)

She rejected the 12.6 dark aubergine sidebar too ("still doesn't look great… you're not using the colour
in the picture") and sent a reference picture — "not a template, but something you can reference".
What the picture does, and what is now built (block `v12.7` at the end of `v12.css`):
- Ground: pale lavender `#F6F3FB` (`--bg-app` when `data-rail=study`, Settings label "Lavender"). The
  sidebar is transparent and sits straight on it; the page is the white sheet. Dark: `#14111B`.
- One anchor colour: DEEP AUBERGINE `--accent:#4A1D4F` (hover `#5C2A62`, dark theme `#93609E`). Not the
  picture's own violet `#7056AA` — that was tried first and she said "it's become lilac". The picture
  shows where the colour goes, not which colour. It carries Quick note, New task, the active view tab (Board/Calendar/Timeline — the
  `.view-head .seg:has(.seg-btn svg)` thumb), "Add task", links, ticks, focus rings, the progress bar.
  Apple blue is gone as the accent. NOTE: `aside#sidebar` re-declares `--accent` (since v11) — change both.
- Sidebar: plain line icons, active row `#E7E1F2`, lavender monogram tile, no tiles, shadows or glass.
- Still flat everywhere: no gradients, blooms or fades in the chrome.
- The greeting header ("Good morning / Anishka") is in the build but she has parked it ("for later") —
  do not iterate on it until she raises it.

## v12.8 — two-tone headings (her Apple Store references)

She approved 12.7's colour ("this is the perfect aubergine") and sent two Apple Store pictures for type:
the big semibold "Store" title in one deep colour, and "The latest. Wonderful and colourful choices." —
first phrase coloured, the rest grey, same weight. Applied to "the greeting… maybe page headings too":
- Tokens `--head` (aubergine `#4A1D4F`, dark `#D9B8E0`) and `--head-2` (grey `#6E6E73`, dark `#98989D`).
- Greeting: one wrapping line, 22px semibold — "Good morning," in `--head`, "Anishka" in `--head-2`.
  The A tile now shows only when the sidebar is collapsed.
- Week title: "Weekly Actions" in `--head` + the week ("14–20 December") in `--head-2` (`.vh-a`/`.vh-b`),
  34px semibold; the small date in the toolbar is hidden because the title carries it. Other view titles
  and note titles (`.ed-title`) take `--head`. Headings inside a note stay black — they are her content.
