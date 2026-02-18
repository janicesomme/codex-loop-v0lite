# SPEC.md — Codex Loop Runner v0-lite (JAWS-compatible)

## Goal
Build a lightweight “Codex Loop Runner v0-lite” that can take ONE task from a JAWS v6-style PRD.md (task contains FILES/DEPENDS/VERIFY/DONE) and drive an implementation loop:
- generate an agent-ready prompt for Codex
- run the task’s VERIFY command(s)
- capture failures and format them for paste-back to Codex
- repeat until VERIFY passes or max loops reached
- produce a PR-style summary (no auto-PR creation required)

This is “v0-lite” meaning: it does NOT need to call Codex automatically. It only prepares prompts + runs verify + captures failures + repeats.

## Non-negotiables
- Must work on Windows with PowerShell (because JAWS v6 is PowerShell-driven).
- Must use git branches (repo must be a git repo).
- Must not require any paid services or network calls.
- Must be safe by default: no installing dependencies, no deleting files, no pushing remotes.

## Inputs
1) PRD file path (default: ./PRD.md)
2) Task ID (required), e.g. "US-003"
3) Optional: max loops (default 5)
4) Optional: verify override (if PRD task VERIFY is missing)
5) Optional: worktree root (default: ./.worktrees/codex-v0lite/)

## Required PRD parsing
- The PRD tasks follow this format:

### US-001: Task Name
**FILES:** path/to/file1, path/to/file2
**DEPENDS:** US-000 (or empty)
**VERIFY:** steps or commands to verify
**DONE:** definition of done

- [ ] acceptance criterion...

The tool must:
- locate the task by ID heading (e.g. "### US-003:")
- extract FILES, DEPENDS, VERIFY, DONE (if present)
- preserve acceptance criteria checklist text

## Outputs (files created)
Inside a run folder (or worktree folder), create:
1) CODEX_PROMPT.md — a prompt the user can paste into Codex to implement/fix the task
2) VERIFY_LOG.txt — full output from running VERIFY commands
3) FAILURE_FEEDBACK.md — paste-ready block containing:
   - what command(s) were run
   - exit code
   - last N lines of error output (default N=200)  <-- POTENTIAL LIMITATION (make configurable)
   - changed files list (git status summary)
4) RUN_STATE.json — state tracking:
   - task id, loop count, current branch name
   - last verify result pass/fail
   - timestamps
5) PR_SUMMARY.md — on success (or final failure):
   - what changed
   - how to verify
   - remaining issues (if any)

## Behavior / Flow

### 1) Preflight checks
- Confirm PRD file exists
- Confirm git repo is present
- Confirm working tree is clean (no uncommitted changes). If not clean, stop with a clear message.
- Confirm the Task ID exists in PRD

### 2) Branch + worktree setup
- Create a branch named: codex-v0lite/<task-id>-<yyyyMMdd-HHmm>
- Create an isolated worktree directory under: ./.worktrees/codex-v0lite/<branch-name>/
- Checkout the branch in that worktree

### 3) Generate CODEX_PROMPT.md
The prompt must include:
- task id + name
- FILES list (and instruction to focus only on those files unless necessary)
- acceptance criteria checklist
- DONE definition
- VERIFY instructions (commands/steps)
- rules:
  - do not introduce new dependencies unless explicitly required; if needed, stop and ask user first
  - keep changes minimal and aligned with existing style
  - after changes, run VERIFY and fix until it passes

### 4) Verify runner
- Attempt to interpret VERIFY as runnable commands if it contains obvious shell commands.
- If VERIFY looks like narrative steps, still log it, but provide a “manual verification reminder”.
- Run VERIFY commands in the worktree and capture:
  - exit code
  - full stdout/stderr into VERIFY_LOG.txt

### 5) Looping
- Loop count starts at 1.
- If VERIFY fails:
  - write FAILURE_FEEDBACK.md with paste-ready failure info
  - increment loop count
  - regenerate CODEX_PROMPT.md with an added section: “Loop N failure context” including the failure summary
  - STOP and tell the user: “Paste FAILURE_FEEDBACK.md into Codex, apply fixes in this worktree, then re-run the script to continue.”
- If VERIFY passes:
  - create PR_SUMMARY.md
  - do NOT push or open PR automatically
  - print next steps: “Review git diff, commit if desired, optionally open a PR manually.”

### 6) Rerun behavior
If the script is rerun for the same branch/worktree:
- load RUN_STATE.json
- continue from the next loop number
- do not create a new branch

## CLI interface (PowerShell)
Implement as a PowerShell script named:
- ./codex-loop-v0-lite.ps1

Parameters:
- -PRDPath (default ./PRD.md)
- -TaskId (required)
- -MaxLoops (default 5)
- -WorktreeRoot (default ./.worktrees/codex-v0lite/)
- -VerifyOverride (optional string)

## Acceptance criteria
- [ ] Can run: `.\codex-loop-v0-lite.ps1 -TaskId US-XXX` in a git repo
- [ ] It creates branch + worktree
- [ ] It generates CODEX_PROMPT.md correctly from PRD
- [ ] It runs VERIFY (or logs manual steps) and captures full logs
- [ ] On failure it produces FAILURE_FEEDBACK.md ready to paste into Codex
- [ ] On success it produces PR_SUMMARY.md
- [ ] No network calls, no dependency installs, no pushes by default

## Questions to ask before proceeding
If anything is unclear, ask ONLY these:
1) Where is the PRD.md located in this repo?
2) What TaskId should we run first?
3) What command(s) should be treated as the VERIFY command if PRD VERIFY is not a runnable command?
