# Changelog

All notable changes to this agent are tracked here.

## [1.2.0] - 2026-11-24

- MyDevFactory QA runs FAIL only on a blocking defect (a failed acceptance criterion, or a concrete correctness, security or data-safety defect). Other observations are listed as follow-ups and never fail the slice. Round 1 reports every blocking defect in one pass.
- Round 2 and later rerun the failed criteria and the full build and test commands, and re-check passed criteria only when the fix touches their code.
- Run each command once per round, keep output to summaries and failures, and read source only to locate a defect. Measured MyDevFactory QA runs took 70–110 model calls each.

## [1.1.0] - 2026-11-10

- Added a Clear communication rule to the Claude Code and Codex definitions. User-facing explanations use clear, simple English, or the language the user requests, with short sentences and familiar words. Terms and acronyms are explained on first use. The explanation says what a change does and why in terms a non-programmer can follow, and still keeps exact file paths, class and method names, evidence, risks and technical detail. Do not invent code locations or claim a check ran when it did not.
- Named the read-only QA workflow MyDevFactory in the Claude Code and Codex definitions and the README. The skill link is [MyDevFactory](https://github.com/dimitriskl/mydevfactory).

## [1.0.0] - 2026-11-04

- Initial public, platform-specific Claude Code + Codex distribution.
- MIT license and step-by-step project/personal installation instructions.
- Version declarations and immutable versioned release snapshots.
- Generalized the original private definition: test frameworks follow the project (xUnit/NUnit/MSTest, Jasmine/Karma/Jest, Playwright/Cypress), build/test commands are discovered instead of hard-coded, and a private task-tool dependency was removed. Added a MyDevFactory read-only QA mode that writes its own verdict into the slice file.
