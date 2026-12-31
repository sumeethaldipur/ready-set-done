# Ready, Set, Done – Presentation Brief

A complete brief for building the presentation and ~5-minute video for the CMU extra-credit assignment "Build Your Own AI Workflow". Everything here reflects the app as it exists now, including what changed during building and testing.

- **Student:** Sumeet (CMU, MS Software Management)
- **Live app:** https://claude.ai/artifact/P2EFyzyNBbdzqqVfifiYU8 (private; opens inside claude.ai)
- **Due:** Sunday, October 4, 2026, 11:59 pm (–1 point per day late)
- **Audience for the video:** someone with no technical background. Avoid jargon; when a technical word is needed, explain it in one plain sentence.

---

## 1. The assignment and how it is graded

Build something with AI that solves a real problem you have. It must use an AI agent, an MCP connector, or a workflow that chains several tools together (a single prompt is not enough). Record a video explaining it to a non-technical person.

| Criterion | Points | Full marks means |
| --- | --- | --- |
| Problem Discovery | 2 | Specific and real, with enough detail that a stranger sees why it matters |
| Solution Architecture | 2 | Fits the problem and clearly explains how the pieces connect |
| Challenges & Limitations | 1 (required) | Specific limitations of this build, plus how it was tested. Missing = no credit for the whole assignment |

Recommended video order: **pain point → solution → demo → challenges and limitations.** Target about five minutes.

Also submit: a short written summary (what was built, which tools), one line on whether the work may be shared with future students, and the disclaimer (Section 12).

---

## 2. The problem (Problem Discovery)

**The pattern:** open-ended tasks feel overwhelming, so I wait until a deadline or an outside jolt forces me to start. Once I start, nothing ever feels finished, so I keep reworking and rehearsing.

**The anchor story:** before a Microsoft recruiter screen, I delayed preparing because I kept looking for "the right preparation before the preparation". Once I knew the likely questions, I kept reworking and re-running answers that were already good. The real prep turned out to be much smaller than the dread around it, and the screen went well.

**Why it matters:** this is not about interviews only. It shows up with quizzes, essays and any task without a clear starting point or a clear finish line. The cost is lost days of avoidance followed by last-minute stress and over-polishing.

**Two current examples used in the demo:**
1. **PM quiz** – study materials (book chapters) sitting in a Google Drive folder.
2. **Microsoft PM intern interview** – open-ended prep with no files at all.

**Why existing tools don't fix it:**
- Motion and Reclaim schedule tasks by priority and deadline, but they don't tell you how to start or when you're done.
- Google Tasks checkboxes don't reserve time on the calendar.

---

## 3. The idea: three lines

| Line | In the app | What it gives me |
| --- | --- | --- |
| **Ready** – the start line | A tiny first step (5 minutes or less) on every session, naming exactly what to open | No more "where do I even begin" |
| **Set** – the time line | The task split into sessions with their own small deadlines, placed into real free time on my calendar | Small early deadlines instead of one big late one |
| **Done** – the finish line | A short list of done checks agreed before starting, plus a one-tap tick when a session is finished | A clear point where I'm allowed to stop |

Near deadlines are deliberate: I start reliably only under deadline pressure, so the app creates many small, early deadlines.

---

## 4. The solution in one sentence (for non-technical viewers)

"It's a page that lives in my Claude account. I type one sentence about what I'm studying for; Claude plans it, finds my study files in Google Drive, and puts short sessions on my Google Calendar around everything I already have – and it remembers my progress."

**Plain-language glossary for the video:**
- **Claude** – the AI assistant that does the thinking and writing.
- **Connector** – like a plug that lets Claude use one of my apps (Google Calendar, Google Drive), only with my permission.
- **Agent** – an AI that decides by itself which steps to take next, instead of following a fixed script.
- **Calendar invite / event** – a block of time on my Google Calendar.

---

## 5. How the pieces connect (Solution Architecture)

**Parts:**
- **The page** – one web page published inside claude.ai (a Claude "artifact"). It has a permanent link and only I can open it.
- **Claude** – reads my request, drafts the finish line, splits the work into sessions, writes first steps, suggests resources, explains re-plans.
- **Google Calendar connector** – reads my existing events and free time, finds the deadline event, writes study sessions, ticks them off, marks missed ones.
- **Google Drive connector** – searches my Drive and reads files (PDFs, Docs, Slides) to understand the material.
- **Scheduler** – ordinary code (not AI) that finds free time and places sessions fairly. Deterministic and tested.
- **Private storage** – saves my plans, sessions and progress so the page remembers them between visits. Private to my account.

**The chain, step by step (what happens after I type one sentence):**

```mermaid
flowchart TD
  A[I type one sentence<br/>e.g. Microsoft PM interview is on my calendar, make it rigorous, use Exponent videos] --> B[Claude reads the request<br/>task, deadline, intensity, materials, friend, busy times]
  B --> C{Deadline on my calendar<br/>or not given?}
  C -- yes --> D[Google Calendar: find the event<br/>Ask me: Is this the one?]
  C -- no --> E
  D --> E{Did I mention my own<br/>files or readings?}
  E -- yes --> F[Agent step: Claude searches Google Drive,<br/>opens folders, picks the files]
  F --> G[Google Drive: read each file,<br/>Claude pulls out the headings]
  E -- no --> H
  G --> H[Claude drafts the finish line<br/>3–5 done checks]
  H --> I[Claude splits the work into sessions<br/>first step, links, YouTube and search links]
  I --> J[Scheduler: read my calendar,<br/>place sessions in free time across days]
  J --> K[Plan preview: one button<br/>Add to my calendar]
  K --> L[Google Calendar: write sessions,<br/>friend check-in, busy notes]
  L --> M[Home: calendar view, tick done,<br/>missed sessions, Re-assess plan]
  M -- missed or slipped --> J
```

**Where the "agent" is:** the Drive search step. Claude is given two tools – "search Drive" and "look inside a folder" – and decides on its own what to search for, which folders to open, and which files to choose, possibly searching several times. Everything else is a fixed workflow where the app decides the order and Claude does specific jobs. Suggested wording: *"It's a workflow that connects Claude to my Google Calendar and Google Drive. Most steps happen in a fixed order, but one step works like an agent: Claude searches my Drive by itself, decides which folders to open, and picks the right files."*

**Safety rules built in:**
- Nothing is written to my calendar until I press **Add to my calendar**.
- Every event the app creates carries a hidden marker in its description. The app only ever changes or deletes events with its own marker – never my other events.
- Busy notes ("I'm going out Saturday evening") become plain events that are not part of any plan.
- A friend is invited only if I name their email in the prompt, and the preview shows it first with a "Don't invite anyone" option.

---

## 6. Features (current state)

**Planning from one sentence**
- One box on the home page: "What are you studying for?" Press Enter or **Make my plan**.
- Claude extracts: task name, kind (study, writing, interview, other), deadline, intensity, materials, friend email and timing, times I can't study, and sources I prefer.
- If the deadline is "on my calendar" or not given, the app finds the event in Google Calendar and asks me to confirm it. If nothing matches, it asks "When is it due?".
- Google Drive is searched **only** when I mention my own materials (readings, slides, notes, a folder, Drive, files). Saying "I have no resources" skips it.
- **Intensity:** interview prep defaults to *intense* (8–14 sessions of 45–90 minutes covering product sense, metrics, execution, estimation, behavioural STAR stories, company research and full timed mock interviews). "Rigorous", "intense" or "thorough" makes any plan intense; "light" gives 3–6 short sessions.
- If a first step is vague, the app fixes it automatically so it names the file to open.

**Resources in every session**
- My Drive files for that session (when found).
- Up to 3 web pages suggested by Claude, labelled "suggested by Claude".
- A YouTube search link (e.g. "Exponent product sense mock interview") – always works.
- A web search link for the topic – always works.
- All of these appear on the plan and inside the calendar invite.

**Scheduling**
- Default study hours 9:00 am–11:00 pm, every day. Sessions 25–60 minutes (longer ones split), 10-minute buffer around other events, 4-hour daily cap.
- Sessions are **spread across the days** before the deadline, each with its own small deadline.
- A final review session close to the deadline.
- Times I said I'm busy are kept free.
- If there isn't enough time, a plain warning lists what doesn't fit and offers "Leave them out".

**Plan preview (the only approval step)**
- Day-by-day list of sessions with time, title, first step and resources, plus "You're done when you can…".
- One button: **Add to my calendar**. Afterwards the app returns to the home page.
- **Adjust** opens the detailed editor (titles, minutes, priority, first steps, deadline, done checks).

**Home page**
- The prompt box, an **Up next** card (dark, amber edge) and the **Calendar**.
- **Calendar:** one week at a time with ‹ › arrows. Shows all my Google Calendar events in grey and study sessions in their plan's colour. Each study session shows its start–end time.
- **Tick to finish:** tap a session to mark it done (✓, struck through, greyed). In Google Calendar it is renamed "✓ Done – …" and turned grey. Tap again to undo.
- **Missed sessions:** once a session's time passes without a tick, it turns **red** with a "Mark completion" tag and two buttons: ✓ Done and ✕ Not done.
- **✕ Not done** crosses it out, renames the calendar event "✕ Missed – …" (red), and immediately opens a **re-plan pop-up** that finds new time before the deadline. Nothing changes until I press **Update my calendar**.
- **Motivation:** a rotating quote about starting small and not being overwhelmed (changes each visit), a weekly line such as "3 study sessions left this week – about 2 h 15 m. Easily doable.", and a line on each plan card such as "Over halfway. Only 2 sessions left – about 1 h 20 m."
- **Your plans:** cards with a progress ring (e.g. 1/5), next session and motivation line.

**Inside a plan**
- **↻ Re-assess plan:** re-reads my calendar, keeps sessions that still fit, and finds new times only for missed, unscheduled or clashing ones. It shows what will change and why, and asks about passed sessions first ("Did you do these?").
- Day-by-day sessions with ✓ Done / ✕ Not done, resources and the finish line.

**Accountability (optional)**
- Typing "invite alex@example.com for a check-in around the middle" adds a random free 15-minute **accountability check-in** in the middle of the plan (or at the end, or at a named time). The friend gets a normal calendar invite that only says I committed to finishing by the deadline.

**Colours on my calendar**
- Each plan gets its own Google Calendar colour (green, orange, purple, sage, red, yellow, pink) – **no blue**, at my request.
- Done sessions turn grey (Graphite); missed sessions turn red (Tomato).

**Other screens**
- **Report:** evidence for the write-up – sessions created, overlaps re-checked against the calendar, estimate vs actual, top-ups, and a "Run scheduler self-tests" button. "Copy summary" copies a text summary.
- **Settings:** study hours and days, session lengths, buffer, daily cap, reminder, which calendars to use, friend accountability, and "Clear all my data".

---

## 7. Demo script (about 1.5 minutes)

Suggested order for the screen recording:

1. Open the app link in claude.ai. Show the home page: prompt box, quote, calendar with existing events in grey.
2. Type: *"Microsoft PM interview is on my calendar. Make it rigorous and use Exponent videos. I can't study tomorrow evening, I'm going out."* Press Enter.
3. Show the progress steps, then **"Is this the one?"** with the interview found on the calendar. Press **Yes, plan up to this**.
4. Show the plan preview: sessions spread across days, first steps, ▶ YouTube and search links, the "Going out" note, "You're done when you can…". Press **Add to my calendar**.
5. Back on home: the new coloured sessions in the calendar next to grey events. Open one in Google Calendar to show the invite with first step and links.
6. Tick a session: it strikes through. Show the "✓ Done" rename in Google Calendar.
7. Show a passed session in red with "Mark completion". Press **✕ Not done** – the re-plan pop-up appears with a new time. Press **Update my calendar**.
8. Optional: a PM quiz prompt that mentions "my week 5–7 readings" to show the Drive search finding the "PM Quiz Items" folder.

Blur personal events and other people's names in the recording.

---

## 8. How it was built and changed (the honest story)

The app started from a detailed written spec and was then reshaped by using it. Each change below came from a real problem found while testing.

| What I noticed | What changed |
| --- | --- |
| The new-task form asked too many questions | Replaced with one prompt box; Claude fills in the details |
| Having to paste Drive links, even though Drive was connected | Claude now finds the files in Drive by itself |
| Drive was connected to a different Google account than the course files | Reconnected Drive with the CMU account; the app reads one level of subfolders (the quiz folder is split by week) |
| "Claude's plan didn't pass every check: Chunk 7 firstStep…" – confusing | Check made smarter; vague first steps are now fixed automatically |
| All sessions were packed into a single day | Scheduler now spreads sessions across days |
| The interface was too complex | Simplified to: type, see the plan, one button |
| Blue sessions in my calendar | Blue removed; existing sessions recoloured |
| Wanted to see my whole calendar in the app | Added the week calendar with all events, sessions coloured by plan |
| The quiz check-in was too much | Replaced with a one-tap tick |
| **Ticking a session made it disappear** (an older version deleted the calendar event) | Ticked sessions now stay, struck through and greyed |
| Missed sessions just sat there | Red "Mark completion" state, ✕ Not done, and an instant re-plan pop-up |
| Wanted a way to recover after slipping | "Re-assess plan" that keeps what still fits |
| Friend accountability had to be set in Settings | Can be asked for in the prompt, with timing |
| Interview plan had no Exponent / YouTube resources and felt too relaxed | YouTube links on every session, preferred sources, and rigorous plans by default for interviews |
| It didn't confirm the interview date that was already on my calendar | Looks up the event and asks "Is this the one?" |
| It searched Drive even after I said I had no resources | Drive is searched only when I mention my own materials |
| A violet/coral redesign looked odd | Switched to a clean black-and-white design with amber highlights |
| The Get Started page was an extra step | Removed; sensible defaults are used |
| After adding a plan, the page stayed on the plan | Now returns to the home page |
| My prompt was still in the box after coming back home | The box now clears reliably after planning |
| The tracker said 0/7 while 9 sessions were on the calendar (it counted topics, not sessions) | The tracker counts sessions; each session is ticked on its own |
| Calendar invites read like jargon ("Ready (5 min):", "Set: … chunk due …") and YouTube was only a generic search | Invites use plain headings (First 5 minutes, This session, You're done when you can, Resources); each session names one specific short video |
| First steps were busywork ("Open Chapter 14, read heading 2") | First steps must now produce something small in 5 minutes (write, list, say out loud); "open/read"-only steps are rejected and rewritten |

---

## 9. Testing (how I checked it works)

- **Scheduler self-tests (9, all passing),** runnable from the Report page:
  1. Buffer – nothing overlaps 2:50–4:10 pm around a 3:00–4:00 pm event
  2. Working hours – every session inside 9:00 am–11:00 pm
  3. Daily cap – no day over the limit
  4. Priority – the high-priority session wins the only free slot
  5. Spread – 4 sessions over 4 days land on at least 3 different days
  6. Splitting – a 150-minute session becomes three blocks totalling 150
  7. Shortfall – 6 hours of work with 2 hours free is reported, not overbooked
  8. All-day, free and declined events don't block time
  9. Daylight saving – sessions around Nov 1, 2026 stay inside working hours
- **Real connector checks:** read real calendar events, real Drive files and a real PDF chapter to confirm the data the app receives.
- **Real run:** a PM quiz plan wrote 7 sessions to my Google Calendar; I inspected them (times, colours, links, hidden marker). This is where the "ticking deletes the event" and "blue colour" problems were found.
- **Feature tests:** each new feature (one-prompt planning, Drive search, calendar confirm, ticking, missed sessions, re-plan pop-up, friend check-in, busy notes, resources) was run end to end on a local copy with stand-in Claude, Drive and Calendar, checking exactly which calendar changes were sent.
- **User testing:** I used the app myself and found most of the problems in Section 8.
- **Before recording:** do one fresh real run (make a plan, add it, tick one session, mark one not done and re-plan, open the Report) and take screenshots for the slides.

---

## 10. Challenges and limitations (specific to this build)

1. **It can't browse the web.** Suggested web pages come from Claude's own knowledge and may be wrong or outdated. Only the YouTube and search links are guaranteed to work.
2. **"Free" on a calendar is not truly free.** It can't see energy, illness, travel time or plans I never put on the calendar.
3. **Session lengths are guesses.** Dense material can take longer than planned.
4. **Ticking is self-reported.** Nothing stops me from ticking early or re-polishing afterwards – the over-perfecting problem is reduced, not solved.
5. **The Report's timing numbers are weak.** A one-tap tick records the planned length as the time spent, so "estimate vs actual" can't show real error, and the "agreement with Claude's verdict" figure is empty since the quiz check-in was removed.
6. **The agent step is narrow.** Only the Drive search is agent-like; it needs Claude's tool use to be available in the page, otherwise a simpler keyword search is used.
7. **Drive search depends on how I phrase things.** It only runs when I mention my own materials, and only reads one level of subfolders.
8. **Opening the page is still on me.** Calendar reminders help, but they don't force me to start.
9. **Re-planning only happens when I ask** (or when I mark something not done), not automatically.
10. **It only runs inside claude.ai while signed in,** and its AI use counts against my Claude plan.
11. **Real bugs found during testing** (and fixed): sessions packed into one day, ticking deleted calendar events, Drive searched when I said I had no resources, the interview date not confirmed, the plan too light.

---

## 11. Tools used

- **Claude (Anthropic)** – planning, reading files, drafting the finish line and sessions, the Drive search agent step, re-plan explanations.
- **Google Calendar** – via its Claude connector: free time, deadline lookup, writing and updating sessions.
- **Google Drive** – via its Claude connector: searching and reading study files.
- **Claude artifacts** – hosting the page, private storage of plans and progress.
- **YouTube and Google Search links** – generated per session for resources.
- **Built with Claude Code** – the AI coding assistant used to write and test the app (how it was made, not part of the product).

---

## 12. Submission items

**Written summary (draft):**
> Ready, Set, Done is a page inside Claude that turns a task I keep avoiding into a plan on my Google Calendar. I type one sentence – for example "Microsoft PM interview is on my calendar, make it rigorous" – and it confirms the deadline from my calendar, finds and reads my study files in Google Drive when I mention them, agrees a short finish line, and spreads short sessions across my free time, each with a 5-minute first step and resource links. Sessions can be ticked off; missed ones turn red and can be re-planned in one step. Tools: Claude, the Google Calendar and Google Drive connectors, and Claude artifacts.

**Sharing line:** *(fill in)* "You may / may not share my work with future students."

**Disclaimer:**
> Disclaimer: This is a student project created at Carnegie Mellon University for educational purposes only. It is not affiliated with, endorsed by, or associated with Anthropic (Claude, Claude Code) or Google (Google Calendar, Google Drive, YouTube), or Microsoft, Exponent, Motion or Reclaim.ai. All trademarks and brand names are the property of their respective owners.

(Remove any names the final video does not mention.)

---

## 13. Suggested slide outline (≈5 minutes)

| # | Slide | Content | Time |
| --- | --- | --- | --- |
| 1 | Title | "Ready, Set, Done" – one line: a study planner that gives every task a start line, a time line and a finish line | 0:10 |
| 2 | The pain point | The Microsoft recruiter screen story: "preparation before the preparation", reworking good answers | 0:40 |
| 3 | It's a pattern | Quizzes, essays, interviews: avoid until panic, then over-polish. Why Motion/Reclaim/Google Tasks don't fix it | 0:25 |
| 4 | The idea: three lines | Ready (5-minute first step), Set (small sessions with near deadlines), Done (finish line) | 0:30 |
| 5 | How it works | One-sentence explanation + the flow diagram (Section 5), connectors explained as "plugs" | 0:45 |
| 6 | The agent step | Claude searching Drive by itself, opening folders, picking files | 0:15 |
| 7–8 | Demo | Screen recording following Section 7 | 1:30 |
| 9 | What testing changed | 4–5 real problems from Section 8 (one-day packing, ticking deleted events, Drive searched anyway, plan too light) | 0:25 |
| 10 | Limitations | 4–5 items from Section 10, said plainly | 0:30 |
| 11 | How I tested it | Scheduler self-tests, real calendar run, feature tests, my own use | 0:15 |
| 12 | Next steps + disclaimer | Ask "how long did it take?" when ticking; make re-planning an agent; disclaimer text | 0:10 |

---

## 14. Visual style of the app (for matching slides)

- **Look:** clean monochrome – white surfaces on an off-white page (#f6f6f4), near-black text (#121212), thin grey borders, very soft shadows.
- **Single highlight colour:** amber (#f5a524) for "now" – today in the calendar, the Up next card's edge, the underline under "studying".
- **Status colours:** green (#13955a) for done, red (#d63c3c) for missed; study sessions use their plan's Google Calendar colour (no blue).
- **Type:** Plus Jakarta Sans throughout, bold and tight for headlines; JetBrains Mono for times.
- **Logo mark:** three short stacked lines – amber (Ready), black (Set), green (Done).
- **Dark mode:** near-black surfaces, white text, same amber highlight.

Screenshots worth capturing for slides: the home page with the prompt and quote; "Is this the one?" confirmation; the plan preview; the calendar with grey events and coloured sessions; a ticked session; a red "Mark completion" session; the re-plan pop-up; a Google Calendar invite showing the first step and links; the Report page with self-tests passing.
