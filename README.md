# Project Audit

Portable engineering audits and responsive UI design for coding agents. Get a ranked report in chat, then decide which measurements or changes to approve. No runtime dependencies or agent-specific scripts.

## Two independent skills

| Skill | Use |
| --- | --- |
| [project-audit](skills/project-audit/SKILL.md) | Read-only engineering and UI review. Findings require approval before edits. |
| [ui-design-rules](skills/ui-design-rules/SKILL.md) | Build responsive interfaces on request. Review-only tasks stay read-only. |

Install both globally with authenticated Git access, or omit `-g` for the current project.

```sh
npx skills add https://github.com/poudelarun/project-audit.git --skill project-audit ui-design-rules -g
```

## Examples

| Prompt | Scope |
| --- | --- |
| `$project-audit full` | All 15 tracks |
| `$project-audit ui` | Copy, spacing, components, interaction and rendered evidence |
| `$project-audit spacing compare create and edit forms` | Field pairs, wrappers and sibling layouts |
| `$project-audit anti-slop` | Redundant code and interface clutter |
| `$ui-design-rules build a responsive invoice editor` | Implement the requested UI and check permitted viewport and state combinations |

An audit reads source and existing authorized evidence. Approve runtime measurements separately from code changes. Missing rendered evidence stays unverified. Example approval wording is “Approve edits to A2 only. No runtime checks.”

Both packages carry the same [responsive design standard](skills/ui-design-rules/references/ui-standard.md) so either works alone. Copy the entire skill directory, including references. For maintenance, edit the design skill's standard, copy it into the audit skill's references folder and check equality before release.

## Install the audit alone

Use a GitHub account with read access to this private repository. Authenticate Git with your usual credential manager, then run from the target project with Node.js and [Skills CLI](https://github.com/vercel-labs/skills).

```sh
npx skills add https://github.com/poudelarun/project-audit.git --skill project-audit
```

Select your agent when prompted. Add `-g` for a user-wide installation. If an existing copy has local changes, compare it before replacing it. Project installations may add files to your working tree. Keep private skill contents out of public commits.

### Manual installation or offline use

Clone once outside the target project with authorized Git access.

```sh
git clone https://github.com/poudelarun/project-audit.git
```

Copy the complete [project-audit folder](skills/project-audit) into your agent's skills directory, for example `.agents/skills/project-audit/` or `.claude/skills/project-audit/` in the target project. Reload the agent if needed. To update, pull the clone with `git pull --ff-only` and compare before copying again.

For agents without native skills, attach [SKILL.md](skills/project-audit/SKILL.md) or give its local path and say “Follow the attached Project Audit instructions for this repository. Report in chat and stop for approval.” For interface work include the linked design standard too.

## Use

- `$project-audit` for a full review in Codex. Other agents may use `/project-audit` or plain language.
- “Focus on tracks 4 and 7 for the checkout flow.”
- “Review all source and test files. Tell me exactly what remains unread.”
- “Approve measurement of A2 only. Leave the code unchanged.”

Expect a coverage summary and numbered findings with evidence, impact, risk, a proposed fix and a verification plan. Missing measurements stay unknown. Approval applies only to the named scope. For example, approving a local edit does not authorize publication.

## Engineering tracks 1–10

Adapted from [Theo's ten prompts](https://x.com/theo/status/2136193752117252340). Open each original topic below. The skill keeps aggressive targets as hypotheses and defers all changes until approval.

| Track | Review output |
| --- | --- |
| [1. History retention](https://x.com/theo/status/2136193754206015597) | Six-month retention gaps and privacy constraints |
| [2. Compute](https://x.com/theo/status/2136193755938222190) | CPU, memory and concurrency bottlenecks |
| [3. Tool latency](https://x.com/theo/status/2136193757372686745) | Wait time by operation and retry overhead |
| [4. Runtime performance](https://x.com/theo/status/2136193758953976207) | Paired benchmarks and adverse conditions |
| [5. Agent evaluations](https://x.com/theo/status/2136193760891724100) | Reproducible failure cases and scoring |
| [6. Code cleanup](https://x.com/theo/status/2136193762397438207) | File coverage and independently challenged removals |
| [7. Service cost](https://x.com/theo/status/2136193763924226372) | Usage, query volume and billable savings |
| [8. Issue and PR triage](https://x.com/theo/status/2136193765660610755) | Evidence, exclusions and draft closure comments |
| [9. Test quality](https://x.com/theo/status/2136193767246094538) | Flake baseline and regression safeguards |
| [10. CI speed and cost](https://x.com/theo/status/2136193768747589704) | Critical path and 30-day cost comparison |

## Boundaries

Read-only behavior depends on the host following instructions. Use read-only permissions for technical enforcement. Private history and bills require explicit scope. The default review skips tests, builds, live requests and file writes. Installation is a separate step. No background jobs or automatic merges are configured.
