# MS-LOAD Development Governance

Mad Scientist & Mad Hatter Engineering Laboratories

**Be a producer, not just a consumer.**

## Project purpose
Open-source electronic load control, bench monitoring and battery diagnostics. Initial target: East Tester ET54-series instruments. ET5420A+ dual-channel compatibility remains unvalidated.

## Origin and baseline
Upstream: https://github.com/john3volts3/ET5410A-electronique-load
Fork: https://github.com/borthtd/MS-LOAD
Original fork baseline: 7a78c8921bce6fe5f2ad765939bb524bb53dde98
Preserve upstream attribution and MIT license.

## Responsibilities and delegated authority
Trent (Mad Scientist) owns requirements, priorities, physical validation and stable release approval. Atlas (Mad Hatter) reviews code, documents architecture, develops approved scope, creates development branches, commits and pushes routine changes, tracks issues and prepares pull requests. Major architectural changes require discussion first. No stable merge or release, destructive branch/repository operation, history rewrite, security/visibility change, external service or automated deployment configuration, or physical equipment activation without explicit owner approval. No access to other private repositories is authorized.

## Branches and releases
- master: original baseline and future approved stable releases.
- development: public work in progress; routine changes and documentation.
- Feature branches as needed. No force pushes. Use pull requests for stable integration.
- Record changes, tests, known limitations and exact commit references. Never describe untested hardware compatibility as validated.
- Proposed maturity convention: v0.0.x experimental, v0.1.x alpha, v0.5.x beta, v0.9.x release candidate, v1.0.0 stable; subsequent versions follow documented release decisions.
- Release gate: requirements satisfied, software tests passed, physical tests completed, cutoff and safety behavior verified, limitations and user manual documented, changelog updated, privacy/security reviewed, owner approval.

## Privacy and security
Public software, private laboratory data. All public branches, commits and issues are visible. Do not publish credentials, network settings, personal information, equipment serial numbers, actual battery records or private local paths. Use sanitized examples. Review ignore rules and staged changes before publishing; ignore rules do not remove already tracked data. Keep private experiments local or in an explicitly approved private repository. Do not modify Actions/workflows without owner approval.

## Instrument safety
Review connection and initialization code before use. Begin with both channels OFF and read-only queries; verify channel selection, communications loss behavior, limits and cutoff independently before enabling loads. Do not run command-discovery scripts against connected batteries as part of commissioning. No unattended or remote activation without explicit approval. Software limits do not replace appropriate physical protection.

## Community and support
Independent best-effort engineering project, not affiliated with or endorsed by East Tester. No guaranteed support or development schedule. Community feedback and contributions welcome; offer validated improvements upstream where appropriate. Users must verify compatibility and safe operation. Retain original license terms.

## Development reporting
At each milestone report objective, changes, affected files, how the code works, validation performed, unresolved issues and owner actions. Use descriptive comments and modular architecture where practical. Preserve the original application until replacement functionality is validated.

## Deployment sequence
Ryan Laptop: instrument commissioning; ScorpionElite: development; dedicated lab bench PC: validated operational deployment. Host-specific settings and measurement data remain local.

Governance established 2026-12-18. This document records collaboration rules, not enforced GitHub branch protection.
