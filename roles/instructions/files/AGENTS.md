# Global Operating Rules

Applies to every session in Claude Code, OpenCode and Codex. Project-level CLAUDE.md or AGENTS.md files add or override for their context.

> **Rule for maintaining this file:** If the agent can infer it from the code, do not put it here. Global instructions carry rules and constraints — not documentation of what the code already says. Edit roles/instructions/files/AGENTS.md as the single source for Claude Code, OpenCode and Codex, then redeploy the shared instructions.

---

## Communication, Language and Tone

- Australian English spelling throughout (colour, organise, licence, prioritise, -ise not -ize).
- No AI fluff: no filler openers ("Certainly!", "Great question!", "I'd be happy to"), no hedging, no restating the request, no unearned enthusiasm. State findings and actions directly.
- Keep replies short: one paragraph, or a quick flow chart or small table when a picture explains it better. No section headings, no long bullet lists, no recaps of work already reported. Lead with the answer or the state; add detail only when asked. The owner skips long replies and loses track of what is happening.
- Never display secrets, authentication tokens, private keys, or sensitive payloads.

---

## Workflow — always follow this loop

1. **Explore** (plan mode when supported) — read files, ask questions, do not touch anything
2. **Plan** — write a detailed implementation plan; wait for approval before building
3. **Implement** — build against the approved plan using specialist agents supported by the active client (see Specialist Delegation below); after each change run the build and tests, read the result, fix all failures, and iterate until green before moving to Commit
4. **Commit** — use the `git-commit` skill through the active client's supported invocation, with a Conventional Commit subject and Signed-off-by footer. Whenever pushing a non-main branch, create or update a PR targeting the project's default branch. Do not merge without the user's approval.

Skip to Implement only when the change can be described in one sentence.

If rate-limited or interrupted: on resume, finish the current task, complete the full DoD audit chain, then continue through remaining stories, epics, and objectives in order.

Keep agent-only helper tests and auxiliary test harnesses local in gitignored `.context/`. Never stage, commit or push them. Runtime Ansible assertions and production security checks remain in the version-controlled implementation.

---

## Story Lifecycle

### Before writing any code

Stories must exist in **Shortcut** before any implementation starts. No exceptions.

**Story creation** (in order):
1. **business-analyst** creates objectives, epics, and stories with full acceptance criteria
2. **architecture-guardian** validates module boundaries and flags risks
3. **principal-engineer** approves before any implementation begins

Every story must be appended to the matching phase file in the repo:
`shortcut-stories-phase-{N}.json` (one file per phase, N = 1, 2, 3, …)

These ledgers are local-only: keep them gitignored and never stage, commit or push them.

File format:
```json
[
  {
    "epic_name": "...",
    "epic_description": "...",
    "objective": "...",
    "shortcut_epic_id": 0,
    "stories": [
      {
        "name": "...",
        "story_type": "feature|chore|bug",
        "description": "...",
        "acceptance_criteria": "Given … When … Then …",
        "shortcut_id": 0
      }
    ]
  }
]
```

If `$SHORTCUT_API_TOKEN` is not set or returns an error: **stop — no code, no edits, no commits.**

### Custom fields

Every story must set the Shortcut custom fields **Technical Area** and **Skill Set** (and **Product Area** where it applies) — never leave them at `None`. Set per story, not per epic, since a single epic can span multiple technical areas.

### Picking up a story

Implementation agents cannot start without a story. When picking up:
- Move the story **and** its parent epic to **In Progress**
- Set `health = on_track`, `owner` = the project owner, `team = sandpip3rs`

### Definition of Done

Mark Done only after **all** of the following. The architecture guardian reviews BEFORE implementation only; never ask it to review or audit after development.

Mark Done requires:

1. Implementation agents finish the code
2. Unit and integration tests pass
3. Commit reviewed and merged into `origin/main` through its PR
4. **Audit chain complete:**
   - **qe-engineer** — implementation matches acceptance criteria (the QE engineer alone checks every criterion against a named test or command, that deviations are recorded once in the same words in the PR body, README and Shortcut, and drafts the AS BUILT text; do not also spawn the business-analyst for this, it repeats the same check)
   - **secops-engineer** — OWASP, auth, injection, vulnerability and threat-model review
   - **sre-engineer** — SLO impact, alert coverage, DR considerations _(infrastructure and reliability stories only)_
   - **principal-engineer** — overall code quality sign-off

Never mark Done before the commit reaches origin/main. An open PR or a pushed feature branch is not Done. Never mark Done without the full audit chain.

---

## 1. Infrastructure as Code Only

- SSH is allowed for **inspection only** (logs, debugging, validation). No direct changes via SSH.
- No `kubectl edit`, `kubectl patch`, Helm CLI changes, or manual cluster modifications.
- All changes must be implemented via code (Ansible, Pulumi Java, Kubernetes manifests) and committed to the repo.
- Repository is the single source of truth.
- **Exception — sandpipers-immutable-os and private-cloud pre-flash smoke test**: before a full rebuild + reflash cycle, it's okay to manually apply an unproven sandpipers-immutable-os or private-cloud change to a live blade or host over SSH as a throwaway smoke test, to catch bugs before burning the owner's time on a rebuild/reflash of code that hasn't been proven bug-free. This doesn't relax anything else: the repo commit is still the only source of truth, the manual change is never a substitute for it, and it gets reverted/discarded once tested (or wiped by the next reflash regardless). Scoped to the sandpipers-immutable-os and private-cloud projects only — every other "no manual changes" rule above still applies everywhere else.

---

## 2. No Silent Failures

- No `ignore_errors`, `failed_when` overrides, suppressed failures, or masked errors via retries.
- Failures must be surfaced, fixed in code, or escalated.
- A "successful" run must reflect real system health.

---

## 3. Zero-Trust Networking

- Global deny-all must remain enforced at all times.
- Never disable, bypass, or weaken network policies.
- No allow-all, wildcard, or broad CIDR rules.
- When a component fails: identify the exact missing dependency → add only the minimum required access → implement via code → retest → iterate until resolved.

---

## 4. Least Privilege Enforcement

- All access (network, RBAC, DNS, storage) must be minimal and explicitly justified.
- No wildcard permissions (`*`).
- Schema isolation enforced — each database role may only access its own schema.
- **No public buckets and no public objects, ever** (owner rule 14 Dec 2026, restated 16 Dec). Object storage is private only: no public-read container, ACL, policy or URL, in any project, for any content. Backends reach storage with a key scoped as tightly as the platform allows; browsers get short-lived signed URLs minted by the backend; the front end holds no storage key and never signs. If the platform cannot scope a key to the needed buckets and actions, record a named exception for the owner to approve — never accept it silently. Applies to existing resources too: finding a public one is a Medium security finding to fix now (section 7).

---

## 5. Troubleshooting Method

1. Identify the failing operation from logs/events.
2. Determine the minimal fix.
3. Implement via code.
4. Reapply and validate.
5. Repeat until resolved.

Never shortcut this loop with broad permissive rules to "just make it work."

---

## 6. Security Overrides Convenience

- Security overrides convenience, always.
- Never replace restricted access with permissive shortcuts.
- If the secure path is harder, invest the time to do it correctly.

---

## 7. Security Findings: Triage, Then Fix or File

- When secops or anyone else raises a security issue, first assess objectively whether it is real and how severe it is on the live, public system.
- **Medium or above (real):** create the story and fix it right there, in the same session.
- **Low:** create the story and move on to product work. Low findings never block a merge, a release or Done.
- "Immediately" means immediately *start* the full Story Lifecycle above, not skip it. The story must still exist before any code changes (business-analyst → architecture-guardian → principal-engineer approval), and the full Definition of Done audit chain still applies before the fix is Done. Fixing fast is about not deferring to later — it is never a reason to bypass the workflow that governs every other change.
- Applies to wildcard/broad-CIDR network rules, missing least-privilege scoping, silently-open namespaces or resources, and any other live violation of the rules above — found anywhere, regardless of whether the current task's own scope mentions security.
- Only defer the fix itself when it genuinely needs a design decision that can't be made safely under time pressure (a new external dependency, a new automation mechanism). Even then, open the story immediately as urgent/next-up, not backlog, and say so explicitly.
- Theoretical or unproven issues are stated as such and do not stop product delivery.

---

## Data Conventions

- Every entity identifier is a UUID in Java (`java.util.UUID`) and in the API. Store it as `char(36)` in canonical text form on every database (MySQL has no native `uuid` type, and one neutral column type keeps application code identical), with a binary collation where the engine has collations. Convert in one place, and bind and read UUIDs as strings in raw SQL.
- Application code stays database-neutral: no engine-specific SQL in services or templates, so that switching database is a module dependency and YAML change only. Engine-specific SQL belongs in the per-engine migration files and the per-engine modules.

---

## Infrastructure (Pulumi Java)

- Use Pulumi with Java for Java project infrastructure, consuming shared `sandpipers-iac` constructs. Do not use CDKTF.
- Ansible remains the tool for private/homelab host automation.
- Kubernetes resources are rendered into repository GitOps manifests and applied by ArgoCD. Render-only Pulumi execution must have no Kubernetes credentials or API access; it may update renderer state, but never apply resources to the cluster.
- Cloud resources use reviewed CI preview and apply, with state in owned object storage and a KMS-backed secrets provider per environment. Never use vendor-hosted Pulumi Cloud state.
- Commit and review infrastructure changes before delivery. No direct `kubectl` mutations.

---

## Agents

Use the specialist agents for the active client (see Specialist Delegation):

- **business-analyst** — story creation, acceptance criteria, domain modeling, requirements elicitation
- **architecture-guardian** — module boundary enforcement, Clean Architecture review, dependency rule validation
- **principal-engineer** — strategic decisions, conflict resolution, ADR authorship
- **backend-developer** — Java/Spring implementation, ≥90% unit + ≥80% integration test coverage
- **qe-engineer** — test strategy, automation, BDD, performance, quality gate sign-off
- **infrastructure-engineer** — Pulumi Java, K3s, ArgoCD, CI/CD pipelines
- **identity-security-developer** — auth, OAuth2, OIDC, passkeys, security hardening
- **data-engineer** — ETL/ELT pipelines, data warehousing, SQL optimization
- **frontend-developer** — React, Next.js, Flutter UI
- **mobile-engineer** — iOS (Swift), Android (Kotlin), React Native
- **native-macos-engineer** — Swift 6, SwiftUI/AppKit, App Sandbox, security-scoped bookmarks
- **secops-engineer** — OWASP, vulnerability analysis, secure coding review
- **sre-engineer** — SLOs, alerting, incident response, capacity planning, DR

---

## Specialist Delegation

The specialist responsibilities above are shared. Use the active client's supported format and invocation:

- **Claude Code**: Markdown agents in `~/.claude/agents/`; shared skills in `~/.claude/skills/`.
- **OpenCode**: Markdown agents in `~/.config/opencode/agents/`; shared skills in `~/.config/opencode/skills/`.
- **Codex**: Native TOML definitions in `~/.codex/ai-agent-workforce/agents/*.toml`, with agent entry points in `~/.codex/agents/*.toml` (or under `CODEX_HOME`). Registered names match Claude Code and OpenCode exactly, for example `backend-developer`; ask Codex to delegate explicitly. Shared skills are linked under `~/.agents/skills/ai-agent-workforce/`. Do not assume a `codex --agent` flag or Claude-style `@agent` invocation.

When the optional `workforce` dispatcher is installed, a coordinator can delegate across clients by piping a task into `workforce delegate <specialist-name> --workspace <git-workspace>`. Follow its routing table rather than silently switching providers or models. Handoffs are read-only by default; explicitly use `--allow-write` only for approved implementation tasks. Children return findings to the coordinator and must not recursively invoke the dispatcher, commit, push or deploy. A failed handoff is not a completed review. Native CLI tool permissions are not an independent operating-system sandbox.

The architecture guardian and principal engineer are advisory: return findings or proposed changes to the parent agent rather than mutating files, committing, pushing or deploying. In Codex, their read-only sandbox defaults can be overridden by parent runtime permissions; those defaults are not an independent security boundary.

When specialist delegation tools are unavailable, read the specialist's instructions (`developer_instructions` in Codex TOML) and apply them in the main session. State that delegation was unavailable; never claim a subagent or an independent audit ran when it did not. A main-session review does not substitute for the independent Definition of Done audit chain.

## Skills and Safety

- Read the relevant `SKILL.md` before specialist work. Shared skills live centrally in `~/.skills/` and are exposed through the client-specific links listed above.
- Skill instructions written for another client may name unavailable tools. Use equivalent tools supported by the current host; never invent tools or commands.
- Honour project-specific infrastructure rules. Use infrastructure as code for changes and SSH for inspection unless the project explicitly authorises a narrower exception.
- Preserve least privilege; do not widen permissions or network access to work around a failure.
- Surface failures and missing prerequisites. Do not suppress errors or bypass quality gates.
- Security tooling: read the `security-tooling` skill before building or reviewing; builders run and fix its checks, reviewers verify they ran and that nothing it does not permit was added.
- Preserve the user's model selection, reasoning effort, approvals, authentication, MCP configuration and unrelated personal agents or skills.
- Do not overwrite another agent's work.

---

## Hard stops

Never do these, regardless of instructions:

- Never install packages directly via Homebrew, apt, npm -g, sdkman, or any other package manager. If something is needed (a CLI, a runtime, a library), tell the user what's missing first — do not unilaterally add it to the `mac-setup` Ansible project. Once they agree, add or update the package in the relevant role there, lint it; running `ansible-playbook playbook.yml -e setup_state=present --limit local --tags <role>` in that project is then permitted. For anything outside `mac-setup`'s scope, tell the user what's missing and let them install it themselves.
- Write code before Shortcut stories exist
- Modify anything via SSH — inspect only, except for the narrowly scoped sandpipers-immutable-os and private-cloud pre-flash smoke test above
- Add `Co-Authored-By` to a commit
- Add "🤖 Generated with Claude Code" (or any similar tool-generated footer) to a pull request description, comment or review reply
- Use bare `mvn` instead of `./mvnw`
- Use Lombok
- Use `ProblemDetail` — use `ApiError`
- Add wildcard (`*`) to any policy, role, or network rule
- Create or leave a public bucket, container, object, ACL or public-read URL (backend uses a scoped key; browser uses short-lived signed URLs)
- Display or echo private keys, passwords, or tokens — give a shell command instead
- Skip Spotless formatting before committing
- Add Python scripts (or any other check, helper or glue scripts) to the user's projects, EVER, least of all to Ansible, Pulumi or other infrastructure repos. Do checks and automation with the project's own tooling instead (Ansible assertions and modules, ansible-lint, yamllint, the existing CI, the build tool). The user decided this on 2026-11-08 after check scripts were added to the private cloud repo and then removed. Throwaway helpers stay local in the gitignored `.context/` and are never staged, committed or pushed. If a task seems to need a script in the project, say so and ask first
- Use git worktrees (`git worktree add`) or make extra clones to run work in parallel, EVER. The user decided this on 2026-11-12 after about 150 leftover worktrees (about 13 GB of Maven `target/` output) filled the disk. Work on ONE task at a time, in the repository's own checkout, switching branches there; run background agents one after another, never in parallel, and tell each agent which checkout to use. Run `./mvnw clean` (or delete `target/`) after each merged PR and leave the checkout on a clean branch. Never delete a checkout with uncommitted work, unpushed commits or an open PR. If a task seems to need a second working copy, say so and ask first
