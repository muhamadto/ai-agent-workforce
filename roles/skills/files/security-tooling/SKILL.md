---
name: security-tooling
description: The approved security tooling per layer (secrets, images and dependencies, Kubernetes config, policy, code, SBOM, signing, runtime, admission, findings, web testing), the rules for using it, and builder and reviewer checklists for every role. Load this BEFORE any build, review or audit that touches code, dependencies, images, pipelines, manifests or infrastructure.
---

# Security Tooling

One shared reference for which security tools are approved, how they are used, and what each role checks. Keep it current in this one place; do not copy tool lists into other skills or agents.

Reviewed: 2026-12-14
Owner: the repository owner
Who may change the approved list: the principal-engineer, through an ADR (see the adr skill).

## Approved tools per layer

| Layer | Approved tools | Placement |
|---|---|---|
| Secrets | Gitleaks (CI), betterleaks (pre-commit hook) | Pre-commit hook and a required CI job |
| Images and dependencies | Grype, OSV-Scanner, Docker Scout | Required CI job on every build; rescan on a schedule |
| Kubernetes config | kube-linter, Polaris | CI against rendered manifests |
| Policy | Conftest | CI, policies kept in the repository |
| Code | Semgrep, CodeQL | Required CI jobs on pull requests |
| SBOM | Syft (generate), Dependency-Track (store and monitor) | CI on every released image |
| Signing | cosign | CI signs images and SBOMs; admission verifies |
| Runtime | Tetragon or Falco | In-cluster, alerts wired to monitoring |
| Admission | Kyverno | In-cluster policy enforcement |
| Findings in one place | DefectDojo | Every scanner above reports into it |
| Web testing | Nuclei | Scheduled and pre-release runs against owned targets only |

Tools not on the approved list are not permitted without an ADR.

Not permitted: Trivy, Snyk, Checkov, KICS, Kubescape, Wiz, tfsec, Tracee, kube-bench, kube-hunter, OWASP ZAP.

## Rules

- Pin every image and tool by digest, never by a moving tag.
- Egress allow-lists name exact hosts. No wildcards, no broad ranges.
- Fail closed: no `|| true`, no `continue-on-error`, no check that can pass when the scanner did not run.
- Do not add helper, glue or check scripts to a project. Use the project's own tooling (build tool, CI configuration, lint rules, assertions).
- Every suppression is reviewed, dated, tied to a story, and has an expiry or a re-review date.
- Use free tools. Any spend needs explicit owner approval.
- Never weaken, skip or remove a gate to get a build green.
- Local pre-release run is mandatory: before any release (image build, release branch or tag), run every approved scanner that applies to the release locally, using the same pinned digests and configuration as CI, and record each tool, version and exit code in the release PR body. Anything that failed in a pull request is re-run locally first and must pass before the release goes ahead. A scan that could not run locally is stated as not run, never as passed.

## Builder checklist (all implementation roles)

- Identify which layers your change touches and run the matching approved checks locally and in CI.
- Fix every finding at its cause. Do not suppress to proceed.
- If a suppression is unavoidable, record the reason, date and story, and get it reviewed.
- Pin new images, actions and tools by digest; add exact egress hosts only.
- Confirm no tool from the not-permitted list entered the change, including in CI files, documentation and dependency manifests.
- Confirm the pre-commit secrets hook ran and passed.
- Before a release, run the applicable approved scanners locally (same pinned digests and config as CI) and put the results in the release PR body.
- If a needed tool is not approved, stop and raise an ADR request with the principal-engineer.

## Reviewer checklist (architecture-guardian, principal-engineer, secops-engineer, qe-engineer, sre-engineer)

- Verify the relevant checks ran on this change and are required (branch protection), not optional.
- Verify the release PR body records the local pre-release scan results (tool, version, exit code); a missing record blocks sign-off.
- Verify no `|| true`, `continue-on-error` or equivalent masks a failure.
- Verify nothing from the not-permitted list crept in, directly or through a base image, action or dependency.
- Verify every new or changed suppression is justified, dated and tied to a story.
- Verify images and tools are pinned by digest and egress hosts are exact.
- Verify no helper or check scripts were added to the project.
- Verify findings reach DefectDojo and, for runtime and admission changes, that alerts and policies are in code.
- Record gaps between this skill and the live CI as a follow-up.

## Per-role focus

- architecture-guardian: tooling placement respects module and pipeline boundaries; raises gaps before implementation.
- principal-engineer: owns the approved list; approves additions only by ADR.
- secops-engineer: owns the scanner configuration and the findings triage.
- infrastructure-engineer, sre-engineer: admission, runtime, signing, alert coverage and image pinning.
- backend-developer, frontend-developer, mobile-engineer, native-macos-engineer, identity-security-developer, data-engineer: run and fix code, dependency, secrets and image checks for their stack.
- qe-engineer: verifies gates are required and fail closed; includes them in the quality gate sign-off.
- business-analyst: includes security tooling checks in acceptance criteria and Definition of Done.
