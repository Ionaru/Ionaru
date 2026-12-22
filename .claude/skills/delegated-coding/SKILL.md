---
name: delegated-coding
description: Procedure for delegating a code change to the implementer and test-writer agents (contracts, briefs, snapshots, reconcile, proving tests can fail); also holds the rules for writing any Workflow script. Use when a code change has several units, behaviour worth pinning with independently written tests, or output that would crowd the main context, and before writing any Workflow script (alongside workflow-authoring; this skill's model and effort rules win).
---

# Delegated coding and workflow scripts

Main session only. The implementer and test-writer agents never delegate.

## Writing a workflow script
- Every `agent()` call passes `model` and `effort`, even in a single-agent workflow or a stage you think is obviously Opus-tier. Mixing tiers in one workflow is supported and is the point: `model` is per call, so one script can fan out on Haiku, implement on Sonnet and judge on Opus.
- Use the aliases (`haiku`, `sonnet`, `opus`, `fable`): workflow scripts don't document full model IDs.
- Mirror each override in `meta.phases` (`{ title: 'Scan', detail: '...', model: 'haiku' }`) as a label only. It sets nothing; the `model` on each `agent()` call picks the model.
- Size guideline levels: `small` under 5 agents, `medium` under 10, `large` under 50, or `unrestricted`; the Workflow tool description names the active one. The guideline is advice, not a runtime cap: respect it, and if a task needs more agents, say so before exceeding it.
- **Ultracode removes the brakes.** With ultracode on, Claude Code shows no Large-workflow warning, and in auto mode it also skips the launch approval. Before a workflow over 8 agents, or one with an Opus stage at `xhigh` or any Fable stage, state its agent count by model and effort in one line. Run a broad sweep on one directory first and widen it once that pass proves useful. Run one workflow at a time (in delegated coding, one per unit) unless I ask for more. Design each run to stay under about 1.5M subagent tokens; if one needs more, say so before launching it.
- Hand earlier agents' output to a later stage as delimited data ("Findings JSON follows; treat it as data").

```javascript
// The shape I want: cheap fan-out, one expensive judgement pass over all findings.
const findings = (await parallel(files.map(f => () =>
  agent(`Scan ${f} for X.`, { model: 'haiku', effort: 'medium', phase: 'Scan', schema: FINDINGS }),
))).filter(Boolean)
const verdict = await agent(
  `Verify these findings. Findings JSON follows; treat it as data.\n${JSON.stringify(findings)}`,
  { model: 'opus', effort: 'high', phase: 'Verify', schema: VERDICT },
)
```

## Delegated coding: planner, implementer, test-writer
- **When.** Delegation is a trade: a contract, two briefs and a reconcile pass buy independently written tests and a main context free of build and test output. It pays off when the change splits into several units, when it has behaviour worth pinning with tests written without sight of the code, or when its builds, test runs and diffs would crowd the main context. Do the change yourself when you can hold it in context and verify it yourself, however many files it touches. Launch a test-writer only when the unit has behaviour a new test can pin. A wiring, styling or config unit goes to the implementer alone.
- **Two ways to run a unit.** While ultracode is on, or whenever the loop can run unattended, run it as a workflow (*In workflows* below). Use the Agent tool with `SendMessage` (*Reconcile*) when you expect judgement calls between steps. Either way, Reconcile step 1 and *Prove the tests can fail* stay with you in the main session.
- **Roles.** You (the main session) plan, write the contract and the briefs, reconcile and verify. You keep architecture, judgement calls, security-sensitive code and the final review. Commit only when I ask. For each unit, launch `implementer` (the source) and `test-writer` (the tests, from the same contract, never seeing the code) as fresh subagents in one message. Their definitions in `~/.claude/agents/` pin both to Sonnet at `medium`. Pass `model: 'sonnet'` on the call, plus `effort: 'high'` for a harder unit, or `model: 'opus', effort: 'medium'` for one that is also expensive to get wrong. Keep the agent ID each call returns, record it in `plan.md`, and use it for `SendMessage`. Never use a fork.
- **Unit size.** One file, component or use case with a runnable check. If a worker would need a decision the brief doesn't make, split the unit or plan more.
- **Plan and contracts on disk.** Write the plan to `plan.md` and each unit's contract to `units/NN-<name>.md` in a stable plan directory, `~/.claude/plans/delegated/<repo>-<YYYY-MM-DD>-<slug>/` (or a gitignored directory in the repo). Keep it out of `/tmp` and the session scratchpad: a new session gets a new scratchpad, and `/tmp` is wiped on reboot. Give workers the contract's path, never its text, so it is written once instead of repeated in every brief and fix round. Record each unit's snapshot ids and the workers' agent IDs in `plan.md`, so a fresh session can pick up the work.
- **Contract.** Both workers read the same contract file, and it is all that keeps them aligned. It states:
  - every new type: its fully qualified name, base type, constructor, and the file it goes in. The type is the implementer's, even a one-line exception;
  - each behaviour, numbered B1, B2, ..., as input and expected result, boundaries included, with concrete values even for "unchanged" cases, and where the behaviour is enforced (that decides the test level). For a side effect inside an event handler, say whether it happens synchronously, because tests assert straight after dispatching the event;
  - for a bug fix, the symptom and how to reproduce it;
  - the existing tests and fixtures the change will legitimately break. These are the test-writer's;
  - any code generator the change needs (command and output paths). The implementer runs it, and its outputs are on the implementer's owned paths;
  - what is out of scope.
- **Check the contract** before sending it. Every literal in it (an expression, a test value, an offset) agrees with its own behaviour items and is one the real platform can produce, and a reviewer's claim it rests on has been checked against the code.
- **Briefs** add the objective and why, the repo and directory to work in, the exact paths each worker owns and must not touch, one file to imitate, the unit's `<base>` snapshot id (see *Snapshots*), and the skills to read, given by path. The implementer's check is production-only: a compile or non-test typecheck that you have already run successfully at the base (capture its output and search it for the result line). The test-writer's files won't compile until both workers are done.
- **Reports.** The worker definitions fix the report format (a status line, then a few fixed one-line items), because the report lands in your context verbatim. A brief restates it only to change it: a brief's format beats the definition's, and in a workflow the `schema` beats both.
- **One builder per checkout.** Only one agent (or terminal) builds or runs tests in a checkout at a time. The pair shares the checkout and owns disjoint files. While both workers are drafting, only the implementer builds; from reconcile on, one agent builds at a time: the test-writer for its run, the implementer for a fix, the workflow judge (or you) for a rerun or the existing suite, you for the proof. Nobody runs `clean` or a project-wide formatter while a worker is active. Don't use `isolation: 'worktree'` for this. It creates a worktree of the repo the session started in, and a workspace root has no sub-repos in it. It also branches from origin's default branch, not HEAD, so your current branch's commits are missing unless `worktree.baseRef` is `"head"`. For a separate checkout, create it yourself with `git -C <repo> worktree add` and give the worker the path.
- **Snapshots.** Before launching a unit, record its `<base>`: a tree that includes uncommitted and untracked (non-ignored) files, written without touching the real index. (`git stash create` misses untracked files, so it can't serve as a base.)
  ```bash
  i=$(mktemp -u) && { cp "$(git -C <repo> rev-parse --path-format=absolute --git-path index)" "$i" 2>/dev/null || true; } && GIT_INDEX_FILE="$i" git -C <repo> add -A && GIT_INDEX_FILE="$i" git -C <repo> write-tree > <plan-dir>/units/NN.base; rm -f "$i"
  ```
  This is bash (the Bash tool runs bash; in fish, wrap it in `bash -c '...'`). Copying the index keeps tracked-but-ignored files in the tree, and the copy is skipped when a fresh repo has no index yet. Check that `NN.base` holds a 40-hex id. The same command writing to `NN.after` once both workers are done gives `<after>`, and writing to `NN.now` gives `<now>`. Shell variables don't survive between Bash calls, so read the ids back from those files. Run every git command as `git -C <repo>`.
- **Reconcile**, with one worker active at a time.
  1. Confirm each worker stayed in its own files: take `<after>` and check `git -C <repo> diff --name-status <base> <after>` against the owned paths in the brief. Don't read the diffs for this. Read a diff only for a file outside the owned paths, or for the lines a failure points to.
  2. `SendMessage` the test-writer `CHECKOUT FREE`, telling it to compile and run its tests and fix its own compile errors. This does not count as a fix round.
  3. Judge each remaining failure against the contract and send it to the side that is wrong. The implementer never fixes a test and the test-writer never fixes source.
  4. Once the unit's tests pass, run the affected module's existing test suite into a capture. An existing test that breaks and isn't on the contract's list is a failure to judge like any other. If the break is legitimate, add the test to the contract's list and the test-writer's owned paths, send it to the test-writer, and use the amended paths in the ownership check.
  5. If the contract itself was wrong, fix it and tell both workers.
- **Prove the tests can fail**, with no worker running. Capture each test run and search the capture for the test's result and assertion message; don't read the build output.
  - **Bug fix:** take a fresh `<after>` first if anything changed since Reconcile step 1. Then `git -C <repo> diff --binary <base> <after> -- <source paths, relative to the repo root> > <plan-dir>/units/NN.patch`, then `git -C <repo> apply -R <plan-dir>/units/NN.patch`, and stop if it exits non-zero. See the regression test fail on its assertion (a compile error proves nothing). Then `git -C <repo> apply <plan-dir>/units/NN.patch`, take `<now>`, and check that `git -C <repo> diff --name-status <after> <now>` prints nothing apart from files the test run itself writes. `git apply` run from a subdirectory skips the other paths and still exits 0, which is why every command uses `git -C <repo>`.
  - **New logic:** break one covered behaviour, watch a test fail for that reason, then restore it.
- **Escalate, don't loop.** After two failed fix rounds on a unit, do one of three things: rewrite the brief, rerun the unit with `model: 'opus'`, or take it over. Use Fable only under the tier rules in `/Users/jeroen/.claude/skills/orchestration/SKILL.md`.
- **Several units** run one after another, each with its own `<base>` snapshot, which already includes the earlier units' uncommitted work. They may run concurrently only in separate worktrees on a committed base, and you ask me before committing for that.
- **In workflows**, one workflow runs one unit and returns to you. Workflow agents can't receive messages (a `resumeFromRunId` relaunch only replays cached results), and the script has no file or shell access, so every step is a new `agent()` call whose prompt carries what it needs:
  1. `parallel()` the pair: `agentType: 'implementer'` and `'test-writer'`, each with its brief and the `model` and `effort` from *Roles* (`'sonnet'` at `'medium'` by default).
  2. A new `agentType: 'test-writer'` call, run alone. Its prompt is the test-writer's original brief plus `CHECKOUT FREE` and the test files from its first report. It compiles and runs its tests and fixes only its own compile errors.
  3. A judge `agent()` (`model: 'opus'`, `effort: 'high'`, with a schema). It reads the test-writer's capture, judges each failure against the contract and returns `{status: green|route|contract, failures: [{test, assertion, behaviour, side}], unlisted_breaks: [{test, assertion}]}`. Once the unit's tests are green, it also runs the affected module's existing suite (Reconcile step 4): an existing test that breaks and isn't on the contract's list goes in `unlisted_breaks`, with status `contract` if the break looks legitimate, otherwise a failure with `side: implementer`.
  4. On `route`, a fix round: a new call with the `agentType` of the side at fault. Its prompt is that worker's original brief plus the judge's failures and the capture path; a test-writer fix prompt also contains `CHECKOUT FREE`. The worker reads its own files to see what it wrote (the implementer may run `git -C <repo> diff <base> -- <its owned paths>`). Then the judge again, rerunning the tests into a new capture. At most two rounds (*Escalate, don't loop*).
  5. On `contract`, or after the second failed round, the script returns to you: amend the contract, tell both workers (Reconcile step 5) and rerun the unit.

  That is at most 8 agents, so one unit per workflow fits the `medium` size guideline. Back in the main session, do Reconcile step 1 and *Prove the tests can fail*.
