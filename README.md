# Ready, Set, Done

A study planner that runs as a Claude artifact. Type one sentence about what you're preparing for, and it builds a plan and puts short sessions on Google Calendar around what's already there.

- **Ready:** every session opens with a 5-minute first step.
- **Set:** work is split into sessions and spread across free time before the deadline.
- **Done:** a short finish line is agreed up front, and sessions are ticked off as you go. Missed ones can be re-planned.

## Files

- `ready-set-done.html`: the whole app in one file (plain JavaScript, with Luxon loaded from cdnjs).
- `ready-set-done-presentation-brief.md`: the problem, architecture, testing notes and limitations.

## Running it

The app needs the Claude artifact runtime. It uses the viewer's Google Calendar and Google Drive connectors, Claude for planning, and the artifact's private storage. Opened directly as a local file, it only shows a notice.

`PAGE_URL_DEFAULT` near the top of the script holds the published artifact's link, which goes into calendar events. Change it if you publish your own copy.

## Tests

The Report page has a "Run scheduler self-tests" button. From the browser console, use `RSD.selfTest()`.

## Disclaimer

This is a student project created at Carnegie Mellon University for educational purposes only. It is not affiliated with, endorsed by, or associated with Anthropic or Google. All trademarks and brand names are the property of their respective owners.
