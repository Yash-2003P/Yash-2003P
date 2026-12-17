## Yash

RHCSA & RHCE certified. Linux and DevOps engineer working across RHEL/Ubuntu, Ansible and Bash,
contributing to [Kestra](https://github.com/kestra-io/kestra) — the declarative orchestration
engine for data workflows — and open-source AI/container tooling.

### Open Source Contributions

[![Contributor](https://img.shields.io/badge/5%20PRs%20MERGED-KESTRA-1F232C?style=for-the-badge&logo=github&logoColor=200062&labelColor=CDC5FF)](https://github.com/search?q=org:kestra-io+author:Yash-2003P+is:pr+is:merged&type=pullrequests)

### Merged pull requests to Kestra

- **refactor(executions): replace explicit any in ExecutionRoot.vue and useExecutionRoot.ts**
  ([#20417](https://github.com/kestra-io/kestra/pull/20417)) — removed the two explicit `any` on
  the execution root page, finishing [#20332](https://github.com/kestra-io/kestra/issues/20332).
  `useExecutionRoot.follow()` was passing the whole `route.params` object into
  `followExecution({id})`, so the extra `namespace`/`flowId` keys were dead weight and the cast
  was hiding the excess-property error that would have flagged it; it now passes the execution id
  alone. `ExecutionRoot.vue` no longer casts `routeInfo` before `useRouteContext`, because both
  branches of that computed already produce a string title. Both files drop out of the
  `explicit-any` baseline the project keeps under `ui/scripts/explicit-any/`.
- **refactor(ui): replace the text-success Bootstrap utility in AddTriggerModal.vue**
  ([#21145](https://github.com/kestra-io/kestra/pull/21145)) — swapped a Bootstrap utility class
  for the design system's own token.
- **[PR #3 title from your Kestra merged PRs]** ([#PR_NUM](https://github.com/kestra-io/kestra/pull/PR_NUM)) — [1–2 line summary].
- **[PR #4 title from your Kestra merged PRs]** ([#PR_NUM](https://github.com/kestra-io/kestra/pull/PR_NUM)) — [1–2 line summary].
- **[PR #5 title from your Kestra merged PRs]** ([#PR_NUM](https://github.com/kestra-io/kestra/pull/PR_NUM)) — [1–2 line summary].

### Other open-source contributions

- **[docker/model-runner](https://github.com/docker/model-runner)** —
  **cli: hint when install-runner options are ignored**
  ([#938](https://github.com/docker/model-runner/pull/938), shipped in `dmr-v0.1.0`) — resolved
  [#907](https://github.com/docker/model-runner/issues/907) where `install-runner` returned early on
  an already-running container and silently skipped requested `--backend`/`--gpu` flags; added a CLI
  hint pointing users to `reinstall-runner` along with unit tests.
- **[withcoral/coral](https://github.com/withcoral/coral)** —
  **[PR title / source spec]** ([#PR_NUM](https://github.com/withcoral/coral/pull/PR_NUM)) — [short summary of your Coral contribution].
- **Community & issue triage** —
  contributed multi-GPU DDP `device_map` debugging and Unsloth Studio roadmap proposals in
  [unslothai/unsloth](https://github.com/unslothai/unsloth) (including
  [#3942](https://github.com/unslothai/unsloth/issues/3942) and
  [#4929](https://github.com/unslothai/unsloth/issues/4929)), Mermaid diagram feature proposals/PR
  work in [alphaXiv/OpenResearch](https://github.com/alphaXiv/OpenResearch)
  ([#430](https://github.com/alphaXiv/OpenResearch/issues/430)), and documentation updates in
  [sandbox-quantum/switch](https://github.com/sandbox-quantum/switch/issues/1923).

### Stack

**Kestra** — Java 25, Micronaut, jOOQ, Gradle, JUnit 5, AssertJ on the backend; Vue 3,
TypeScript, Vite, Pinia, Vitest and Playwright on the frontend; H2, PostgreSQL and MySQL for
persistence.

**Linux & DevOps** — RHEL and Ubuntu, Ansible, Bash, systemd, Nginx, Docker and cloud
infrastructure.

**Also** — Python, Node.js/Express, Go and Rust.

### Pinned work

- [linux-infra-intern-lab](https://github.com/Yash-2003P/linux-infra-intern-lab) — Ubuntu Server
  baseline lab with Bash automation, Nginx, systemd, UFW, validation scripts and hardening notes.
- [LeapAI-Assist](https://github.com/Yash-2003P/LeapAI-Assist) — AI-native onboarding assistant for
  openSUSE Leap.
- [College-Appointment-System](https://github.com/Yash-2003P/College-Appointment-System) —
  Node.js/Express appointment API with JWT roles and MongoDB, deployed on EC2 + DocumentDB.
- [mal_rag](https://github.com/Yash-2003P/mal_rag) — [1-line description of your Python RAG project].
