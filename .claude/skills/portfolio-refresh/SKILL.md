---
name: portfolio-refresh
description: Refresh the portfolio (Now tab, projects, AI work and Fleet pages, CV) from UPDATES.md, a new CV in cv/inbox/, the run prompt, Matt's GitHub repos, and changes to his harness, Fleet, plugins and skills since the last run. Opens one PR only when something changed.
---

# Portfolio refresh

This repo is a no-code portfolio for clients, recruiters, prospects and partners. Never add source code from client projects. Never add long technical documents.

The repo is **public**, and so is every branch pushed to it. Most of the sources this skill reads are private. Never publish a private repo's name, an organisation or client name Matt hasn't named, an internal host, server or org id, a cost figure, or anything from the private state file.

## Where things live

- `data/portfolio.json`: drives the dashboard (`index.html`). It holds `updated` (YYYY-MM-DD), `profile`, `brand` (tagline, pitch and the three services shown on the Now tab; change only when Matt asks), `stats`, `now` (current work), `projects` (cards, newest first), `experience`, `education` and `skills`.
- `projects/<slug>.md`: one short write-up per project, following `projects/_TEMPLATE.md` (about half a page).
- `README.md`: mirrors "Currently working on" and the "Selected work" table. Keep it in sync with the JSON.
- `ai-work.html`: the AI work page, which shows the harness. The timeline is the `steps` array in its script (`when`, `title`, `short`, `what`, `why`, `diff`, `src`). The "My own tooling" section holds tag cards for Skills, Agents and Plugins, Hooks, and Mods and Monitors.
- `fleet.html`: the Fleet page. What Fleet does is in the two "What … gets" lists, each item badged `badge live` (built and in use) or `badge next` (roadmap). Fleet also has `projects/fleet.md`, a card and a `now` entry with slug `fleet`.
- `cv/Matthew-Grinaker-CV.pdf`: the published CV.
- **Private run state** (never commit it): `/mnt/project-files/portfolio-refresh/state.json`, with snapshots of Matt's own skills and plugins in `/mnt/project-files/portfolio-refresh/snapshots/`. It holds:
  - `lastRun`: when the previous run started its checks. "Since the last run" means since this time.
  - `exclude`: projects this refresh never proposes or edits, because Matt handles them himself (Wizzbee is on the site, but only Matt changes it). Match them case-insensitively against a repo's name, its description and its README title, because a repo can carry an old name.
  - `repos`: every repo seen so far, keyed `owner/name`, each with one of `slug` (already in the portfolio, as a project slug or `ai-work`), `ignore` (with a reason), `pending` (proposed to Matt, waiting for his answer, with `summary` and `recommend`) or `declined`.
  - `watch`: the Fleet repo, and the repos behind harness steps on the AI work page, with commit patterns to ignore.
  - `skills` and `plugins`: what was installed at the last run (`updatedAt`, `own`, and for skills `sha256` and `harness`).
  - `pendingPublish`: changes that are in an open PR but not yet on `main`, with the PR number, the `lastRun` before that PR (`since`), and the repos it mapped to a slug. A change only counts as published once its PR is merged.

## Steps

1. **Load the state.** Fetch `main` and merge it into the branch before anything else: Matt and other tools also edit this repo, sometimes on the same day. Read `state.json`. Then reconcile `pendingPublish` with its PR (`gh api repos/matthew-grinaker/Recent-Projects/pulls/<n>`):
   - **Merged:** the changes are published. Clear `pendingPublish`.
   - **Still open:** keep working on that PR's branch. Merge `main` into it and add this run's changes to the same PR. Also work through its unresolved review threads, because the repo won't merge a PR while any are open.
   - **Closed without merging:** nothing in it was published. Set `lastRun` back to its `since`, return the repos it mapped to `pending`, clear `pendingPublish`, and tell Matt once in the run message.

   If `state.json` is missing, rebuild it with `lastRun` set to `updated` in `data/portfolio.json`, map each repo that is clearly an existing project to its slug, and say in the run message that the state was rebuilt.

2. **Manual changes.** Collect the `## Pending` lines in `UPDATES.md`, any PDF in `cv/inbox/`, and any updates Matt gave in the thread or the run prompt that aren't in the portfolio yet.

3. **New repos and projects.**
   - List every repo Matt can reach with the `list_repos` tool (limit 200). It covers his own account, his organisations and client repos. In this environment `gh api users/...` is refused, and `gh api "search/repositories?q=user:matthew-grinaker"` only covers his own account.
   - Skip repos already in `repos`. A repo seen before can be missing from the list; that doesn't mean it was deleted, so keep its entry. For each new one, attach it with `add_repo` (read access), then read `gh api repos/{owner}/{repo}` and its README (`gh api repos/{owner}/{repo}/readme -H "Accept: application/vnd.github.raw"`).
   - Record it as `ignore` when it matches `exclude`, is a fork, is empty, is a starter template with no README of its own, has nothing to describe, or is older than 2025. Record it as `slug` when it is part of a project already in the portfolio (a frontend or backend split, a backup or test copy, a client's main repo).
   - Repos get renamed and moved between organisations. A new repo whose README title and content match a known repo that has dropped out of the list is that repo under a new name: give it the old entry's mapping, and move any `watch` entry to the new name. Never publish the new name if it is private.
   - Everything else is a **candidate**. Write a one-line plain summary from its README, plus a recommendation (add as a project, fold into an existing write-up, or skip), and record it as `pending`.
   - **Never publish a candidate until Matt says yes.** Ask him in the thread: one message that lists every pending candidate with its summary and recommendation, so he can answer line by line. List them again in the next run's message if he hasn't answered. After two asks with no answer, stop listing the old ones: say in one line how many are still open, and list only candidates that are new since the last message.
   - When Matt says yes, do what he approved. To add it as a project, follow "A new project" in step 7 and map the repo to the new slug. To fold it into an existing project, add its work to that project's write-up (and card, if the outcome or stack changes), and map the repo to the existing slug; never create a second card or write-up for it. When he says no, set it to `declined` (or add the name to `exclude` if he says never) and don't ask again.

4. **The harness since the last run.** "The harness" is Matt's agent delivery harness shown on the AI work page: his own orchestration skills (`harness: true` in the state) and the repos under `watch.harness`.
   - The skills manifest is `/root/.claude/skills/synced/*/manifest.json` (`name`, `updatedAt`, `isOwn`). Each skill's text is in the same folder at `<name>/SKILL.md`. If the manifest is missing, use the `ListSkills` tool, which gives names only.
   - For each own skill whose `updatedAt` or hash changed, diff its `SKILL.md` against the snapshot and describe the change in plain words.
   - For each harness repo, read commits since `lastRun` (`gh api "repos/{owner}/{repo}/commits?since=<lastRun>&per_page=100"`, paging as needed). Count only merged PRs and `feat:` commits. Ignore fixes, tests, docs, chores and commits that match the repo's ignore pattern (content commits such as "brain put").
   - A change to how the harness works (a new role, gate, eval, guardrail or tool) gets a new timeline step, or an update to "Today's harness" and the tooling tags. `when` is the month of the change, and `src` names the skill or repo in generic words. A wording or formatting change gets no site change. Mention it in the PR body only.
   - Save the new snapshots.

5. **Fleet since the last run.** Read merged PRs and `feat:` commits in the `watch.fleet` repo since `lastRun`, and the README sections they touch.
   - A feature counts as built (`badge live`) once it is merged to main and in use. If it ships switched off, or its PR says it still needs set-up or a first run with Matt, don't publish it yet: note it under `watch.fleet.held` and mention it in the run message, then check it again next run. Roadmap items stay `badge next`; don't flip one to `live` for a partial step towards it. When a `next` item on `fleet.html` is now built, change it to `live` and use the README's wording. A new capability a reader would notice goes in the matching `fleet.html` list and in `projects/fleet.md`, and in the AI work page's Fleet step if it is major.
   - Skip fixes, tests and accessibility polish unless they change what a reader would understand Fleet to do.
   - The product is "Fleet", never "Claude Fleet". "Claude" refers only to Anthropic's Claude.
   - Describe servers and environments generically ("staging and production, production read-only"), never by host name.

6. **Plugins and skills since the last run.**
   - The plugins manifest is `/root/.claude/plugins/synced/*/manifest.json`. A plugin's `name` there is often an id, and its real name is in `<name>/.claude-plugin/plugin.json`. `marketplaceKind: account_uploads` marks Matt's own uploads. In the skills manifest, `isOwn: true` marks Matt's own skills. The `ListPlugins` tool can return nothing even when plugins are installed, so trust the manifest.
   - **A changed own plugin:** when an own plugin's `updatedAt` or version differs from the state, compare its files (skills, commands, agents, hooks and MCP servers listed in its folder) with the snapshot in `snapshots/plugins/<name>.json` (file paths and hashes). A new or removed capability is handled like a new own plugin, below. A version bump with no change in what it can do gets no site change. Save the new snapshot.
   - **A new own skill or plugin** that is agent or delivery tooling gets a tag on the right card in "My own tooling" on the AI work page. Use a generic label with no client or employer name. If it changes the harness, handle it as in step 4. A personal or back-office tool (payroll, statements, quotes) goes in the run message for Matt to decide on, and is not published by default.
   - **A new third-party plugin or skill** (catalog installs, Anthropic examples) is not Matt's own work and never goes on the site as his tooling. List the names in one line of the run message. Ignore version bumps.

7. **Apply the changes.**
   - **New CV (a PDF in `cv/inbox/`):** extract the text with `pdftotext -layout`. Replace `cv/Matthew-Grinaker-CV.pdf` with it and delete the inbox copy. Update `profile`, `stats`, `experience`, `education` and `skills` in the JSON. Compare the CV's "Recent Projects" section with `now` and `projects`: add new projects (a write-up, a card and a README row), and update the status, outcome and stack of existing ones.
   - A status change (e.g. "X is live"): update the card's `status` and `highlight`, the write-up's status line and outcome, and the README row. Move a shipped item out of `now` into `projects`.
   - A new project: write `projects/<kebab-slug>.md` from the template, add a card to the top of `projects`, add a README row and, if it's in progress, add a `now` entry.
   - A finished or dropped current item: remove it from `now` and from the README "Currently working on" list.
   - On `ai-work.html` and `fleet.html`, change only the data described above (steps, tags, list items, badges), and keep their markup and style. Re-read each file just before editing it, because other threads edit these pages too.

8. **Writing rules:** use plain business language for a non-technical reader, and lead with outcomes. Never invent metrics, clients, dates or roles. If a fact is missing, leave it out. Name a client only if Matt named it; otherwise describe it, e.g. "A South African property group". Keep `now` short: at most 4 items shown as cards.

9. **Validate.**
   - Run `python3 -m json.tool data/portfolio.json`.
   - Every `slug` in `now` and `projects` must have a matching `projects/<slug>.md`. A `now` item may omit `slug` for a personal focus with no write-up, but it then needs `title`, `status` and a short `highlight`.
   - Every README link must resolve.
   - When `ai-work.html` or `fleet.html` changed, open each page in headless Chromium and confirm it renders with no console errors (the `run-recent-projects` skill can serve the repo).
   - Grep the diff for every private repo name and organisation name in the state file. None may appear.

10. **Publish.**
    - **Nothing to publish and nothing to report:** make no branch, commit or PR. Update the state and end quietly.
    - **Nothing to publish, but something to report** (new candidates, a new third-party plugin, a new back-office tool waiting for Matt's decision, a held Fleet feature, or a source that couldn't be read): make no branch, commit or PR, and post one short message with only what's new since the last message.
    - **Something to publish:**
      1. Set `updated` to today's date and update the "_Updated …_" line in the README.
      2. Empty the `## Pending` list in `UPDATES.md`, keeping the heading.
      3. If `pendingPublish` names an open PR, commit to its branch and push. Otherwise start the branch your session may push to (otherwise `portfolio-refresh/<YYYY-MM-DD>`) from `main`, commit and push.
      4. Open one PR titled "Portfolio refresh <date>", or update the open PR's body, so it lists each change. Group the changes as manual updates, new projects, harness, Fleet, and plugins and skills.
      5. Assign the PR to `matthew-grinaker`.
      6. Post Matt the PR link and, in the same message, any pending candidates and the third-party plugin line.

11. **Save the state.** Set `lastRun` to the time the checks started, and save `repos`, `skills`, `plugins` and the snapshots. When this run published through a PR, record it in `pendingPublish` (keeping the earliest `since` if the PR already had one), so step 1 of the next run can tell whether it was merged. If a source couldn't be read (an API refusal or a missing manifest), keep the old `lastRun` and say which source failed, so the next run checks it again.
