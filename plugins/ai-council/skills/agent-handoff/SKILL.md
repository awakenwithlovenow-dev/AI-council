---
name: agent-handoff
description: Use when handing work to or from another agent (Codex, a headless claude -p run, a subagent), writing a prompt or command another tool will run, republishing an artifact another session may have changed, or running long jobs while the user waits. Covers checking settings and capabilities first, review-loop formats and progress reporting.
---

# Agent handoff

Every rule here was learned from a real failure.

## Before giving the user a command or prompt
- Read the settings that command will run under (`.claude/settings.local.json`, `settings.json`) before choosing flags. A flag can downgrade what is already set; for example, `--permission-mode acceptEdits` overrides a project default of `bypassPermissions`.
- Check what the other agent can actually do. Neither Codex nor headless Claude can use a physical phone, see the user's screen or reach the user's logins from a sandbox. A `claude -p` call from another tool's sandbox may be "Not logged in"; tell the user to run `/login` in a normal terminal, and have a fallback.
- Give the receiving agent a fixed reply format (STATUS, VERIFIED, FIXED, FOR <other agent>, FOR <user>, PUBLISHED) and an explicit loop rule (when to stop, when to send again).

## Receiving a handoff
- Verify its claims against the files: replay patches, run its tests, look at its images. Treat its report as claims, not facts.
- Back up its evidence folders before re-running shared suites.
- Respect constraints it records from the user (for example, "publish nothing this round"), even if an older prompt says otherwise.

## Parallel chats for the owner (24 Nov 2026)
- When the owner wants several workstreams in parallel, or "a new thread with multi threads", start ONE new hub chat with a full written brief (save it to a file first). The hub starts its own side chats. Never start the side chats from the current chat: they report back to whoever started them, and the owner did not want that ("i dont want any of the sub thread rpoerting to this thread").
- The app cannot move a side chat under another chat. Detaching only lifts it to the top level. Getting this wrong costs stopped sessions and orphaned chats.
- Detach the hub if it should stand alone. After the handover, the first chat no longer messages the threads; one message to the hub says what it now owns.
- Each thread gets its own folder, touches nothing outside it, reads anything, and carries the owner's standing rules in its brief.

## Artifacts and publishing
- Read the live artifact before republishing one you have not read in this session. If refused, diff the live copy against your previous build before overwriting.
- Publishing to a live site always needs the user's explicit yes, every time.

## While long jobs run
- Start a monitor that reports each step's start, end and failure, and tell the user what is running and roughly how long it takes.
- Do not go silent for more than a few minutes. Report the results that have landed.
- Background servers die at their time limit. Check the server with `curl` before each test run, and restart it when needed.

## Another agent's work and the owner's data
- When asked to review another agent's app, test it with its own tests and fixtures, and read its README for the owner's standing holds (for example, "no assistant-started live calls") before running anything that spends allowance or creates threads.
- Do not copy the owner's real records to inspect them; use fixtures, or ask.
- A review of another agent's app is advice. Write it to a file and offer a paste-ready prompt for that agent. Do not edit its code unless the owner asks.
- Silence recurred in the council build: the system had to prompt "say what you're doing" several times. Give a one-line status before every wait of more than a minute, and whenever a background job reports.
- It recurred a fourth time on 18 Nov 2026 (about ten prompts), mostly while reading long files and between tool calls in a long chain, not only while waiting. Say one plain line before each step of a chain (reading, patching, testing, rebuilding), not just before waits.

## Watching long jobs
- A Monitor expires (the default is 5 minutes). For a single "tell me when done" notice, run a background `until grep -q DONE log; do sleep 10; done; summary` instead. For step-by-step progress, set timeout_ms to the maximum and re-arm on expiry.

## Recovering a stalled Codex thread, and measuring its cost (24 Oct 2026)
- A Codex thread that stalled on a disconnect is not lost. Its full transcript is at `~/.codex/sessions/<yyyy>/<mm>/<dd>/rollout-<timestamp>-<id>.jsonl`. Find it with `grep -l "<report filename>" ~/.codex/sessions/<yyyy>/<mm>/*/*.jsonl`. Its files written so far are on disk too; check those first, then pull the last reasoning and tool outputs from the log to rebuild what was unfinished. Wait for any thread that comes back online to finish before judging it.
- Token cost per thread is in the same log: the last `"total_token_usage":{...}` line gives input, cached input and output tokens. Fresh input is input minus cached. Sum across every log that mentions the report's filename (the count may include helper threads, so call it an upper bound). Today's four Astra reports: 39 logs, about 300M input of which 287M cached, 13M fresh, 1.3M output.
- Judge a recovered report by checking a sample of its references against their sources before anything enters the register.

## Long sessions and other agents (24-25 Oct 2026 rows E1, E3, E4; wired in 29 Nov)
- **Judge another agent by its file write times, not its last line.** A Gemini thread said "proceeding to the next batch" and had stopped hours earlier: 7.5 idle hours.
- **Prompts for another agent are paste-ready files,** one per task, with the model and effort in the filename. A task list inside a handoff is not a prompt.
- **A session past two compactions, on a laptop with little free memory, starts losing tool calls mid-run.** Check free RAM (browsers and leaking helper processes), write state to disk, and hand off to a fresh session rather than push on.

## Debriefs and review prompts for another AI (27-28 Nov 2026, rows S6 and later)
- **Before writing a debrief for another AI or project, ask whether the owner wants my own working rules in it.** The default is only three things: what I did, what the owner instructed, what I created (S6).
- **A review prompt for another AI must name the owner's fixed decisions,** so the reviewer does not argue them back. Leave out any area the owner rules out: on 28 Nov he took all legal review out of the website prompt.
- **Each finding the other AI returns is checked on the live page before anything changes.** Sort the findings into real, not real (with the measurement), and against the owner's decisions; fix only what the owner approves.
