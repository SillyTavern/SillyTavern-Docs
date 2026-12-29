# SillyTavern-Docs: guide for contributors and review agents

This repository is the official user and contributor documentation for SillyTavern. Read [CONTRIBUTING.md](CONTRIBUTING.md) for the Retype build, linking and formatting conventions. The SillyTavern repository and its maintained [contributor guidance](https://github.com/SillyTavern/SillyTavern/blob/release/AGENTS.md) provide the implementation and project policies.

Write for the person trying to use or develop SillyTavern, not for someone who already knows its code. Verify technical claims against the implementation or maintained documentation for the version described. Clearly distinguish released behavior from unreleased staging features.

## Code Review Rules

- Flag incorrect or misleading instructions, examples, option names, prerequisites or defaults with a concrete user consequence. Check the relevant SillyTavern implementation or linked authoritative page, distinguish release from staging, and show the corrected instruction or source. When evidence is unavailable, state what needs verification, not that the claim is false.
- Preserve the established contribution and integration guidance: do not present a new first-party provider as accepted, one provider as privileged, a third-party service as endorsed, or a feature as supported when current policies say otherwise. Link the correct existing guidance or explain the safe documented path.
- Flag broken internal page/heading links, incorrect asset paths, accidental navigation or URL changes, and macro examples that Retype would interpolate (use `templating: false` where needed). Refer to [CONTRIBUTING.md](CONTRIBUTING.md). Check build warnings when actually available; do not claim a build was run without evidence.
- Flag omissions that make the documented task materially impossible to complete: missing setup, version constraints, necessary steps, actual consequences or an actionable way to resolve common failures. Preserve meaningful qualifications. Do not rewrite prose merely for preference or require every optional detail.

### Contributor-facing feedback

Be clear, friendly and direct in English. Prioritize instructions that would actually mislead or block readers, then meaningful documentation gaps. For each finding, explain the reader's problem and offer concrete corrected wording, a missing step or the relevant source. Group related issues, avoid a generic checklist or pedantic grammar comments, and do not assume that a writer used AI. Do not disclose potential vulnerabilities in public review comments; use [SillyTavern's private reporting route](https://github.com/SillyTavern/SillyTavern/security).
