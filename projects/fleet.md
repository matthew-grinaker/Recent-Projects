# Fleet

A control room for AI coding agents: one page to see and steer every agent session, on my machine and in the cloud.

**Client:** In-house tool · **Role:** Designer & builder · **Year:** 2026 · **Status:** In daily use

## The problem

Running many AI agent sessions in parallel means losing track of what each one is doing, and work stalls whenever an agent needs an answer while I'm away from my desk.

## What I did

- Built a live view of every session's task list, including nested sub-agents. It now also shows the agents working inside cloud sessions and project threads, on a live map of who is working on what.
- Made it possible to message any session directly, and to answer agents from Slack or from my phone, anywhere, over a private network with nothing opened to the internet.
- Added a home screen for the day: what needs me first, today's tasks, open pull requests, a weekly scorecard of how long agents waited on me, and a close-the-day routine.
- Added a server view for StockChain's staging and production: health, backups and what is waiting to be released. Production is read-only.
- Required approval for every write, and built self-update with rollback.

## Outcome

- Lets one person supervise a fleet of agents safely, without being tied to a desk.

**Built with:** Node.js, Electron, Slack Bolt, Claude Code hooks
