# Changelog

## v0.2.0 — Experimental

Changes since the [initial repository version](https://github.com/vick414/product-discovery-skill/commit/d4545d913e0a7533920174d728e272fb87bd7b76).

### Added

- A review prompt that offers approval of a named revision, changes or stopping when a response is ambiguous.
- Explicit `Approved revision` and `Approved on` fields at closure when the date is known.
- Guidance for reconciling older briefs that retain proposal labels or superseded decisions after approval.
- Project installation instructions for sharing one copy across Codex, Claude Code and OpenCode.

### Changed

- The interview distinguishes a single incident from typical impact and checks interactions between requirements, including exceptions and recovery.
- Accepted proposals retain links to their source questions and affected requirements. The agent updates their status throughout the brief.
- Approval, permission to edit, the product decision and permission to begin specification are handled separately.
- The agent is instructed to compare changes in memory and avoid auxiliary files inside or outside the project.
- Handoffs distinguish functional questions from technical choices and preserve measurement conditions, privacy boundaries and superseded decisions.

### Known limitations

- A model may still produce a handoff for a mismatched revision or reopen a settled question. Verify the approval record and the proposed handoff before starting SDD.
- The skill provides written guidance. File access and execution limits depend on the host environment.
