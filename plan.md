# Wave Program Contribution Plan

Anchor-Kit is a TypeScript SDK for building Stellar Anchors. During each sprint, maintainers can post small, scoped issues that contributors can pick up independently. Issues should explain the user problem, point to relevant code or SEP guidance, list acceptance criteria, and name the checks needed for a complete pull request.

## Work we can post

- **Bug fixes:** Reproduce and fix incorrect behavior in SEP-10 authentication, SEP-6/SEP-24/SEP-31 flows, webhooks, persistence, queues, transaction watchers, or Express integration. Include a failing regression test and cover relevant edge cases such as malformed input, retries, and shutdown.
- **Features and SEP coverage:** Add focused endpoints, configuration options, lifecycle hooks, or protocol behavior that fits the SDK's existing modular design. Each issue should define the expected API and behavior, identify the applicable SEP requirements, and avoid bundling unrelated protocol work.
- **Testing and reliability:** Add unit or integration coverage for uncovered paths, database adapters, duplicate webhook delivery, cleanup and retention, error handling, and background-job lifecycle. Improve fixtures or package-consumer checks where they expose real compatibility gaps.
- **Documentation and examples:** Clarify setup, configuration, security requirements, and operational behavior. Add or improve examples and guides for Express mounting, raw webhook body capture, trusted proxies, request limits, database setup, and graceful shutdown. Keep examples aligned with the public API.
- **Developer experience and compatibility:** Improve TypeScript types and error messages, fix build or declaration output, and address supported Node/Bun, package-install, or consumer integration issues. Scope changes to a clear compatibility target and include a reproducible check.
- **Security and maintenance:** Address validated security or dependency issues, input validation, secret handling, SQL behavior, and safe defaults. Define the affected surface and expected behavior so changes can be reviewed without broad refactors.

## Sprint issue shape

Prefer tasks that one contributor can complete within a sprint. A useful issue includes:

1. **Context:** What problem does this solve, and who encounters it?
2. **Scope:** Which module, endpoint, adapter, or document is involved?
3. **Acceptance criteria:** Observable behavior and any compatibility requirements.
4. **Completion checks:** Relevant tests, type checks, build/package checks, or documentation updates.
5. **Dependencies:** Related issues, protocol references, or decisions needed first.

Contributors should claim an available issue, share progress during the sprint, and open a focused pull request that links the issue. Maintainers review against the acceptance criteria, provide actionable feedback, and adjust scope when discoveries make the original task too large.
