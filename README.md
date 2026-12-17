## Yasharth Panwar

[![RHCSA](https://img.shields.io/badge/Red_Hat-RHCSA-1F232C?style=flat-square&logo=redhat&logoColor=EE0000)](https://www.linkedin.com/in/yashpanwar88070)
[![RHCE](https://img.shields.io/badge/Red_Hat-RHCE-1F232C?style=flat-square&logo=redhat&logoColor=EE0000)](https://www.linkedin.com/in/yashpanwar88070)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-yashpanwar88070-1F232C?style=flat-square&logo=linkedin&logoColor=0A66C2)](https://www.linkedin.com/in/yashpanwar88070)
[![Hugging Face](https://img.shields.io/badge/Hugging_Face-Yashp2003-1F232C?style=flat-square&logo=huggingface&logoColor=FFD21E)](https://huggingface.co/Yashp2003)

Linux and DevOps engineer (**RHCSA & RHCE** certified) moving from bare-metal systems (RHEL/Ubuntu,
Ansible, Bash, `systemd`) into cloud infrastructure, container runtimes, and open-source
tooling — contributing to [Kestra](https://github.com/kestra-io/kestra),
[Docker Model Runner](https://github.com/docker/model-runner), and local VLM/OCR inference.

---

### 🛠️ Open Source Contributions

[![Contributor](https://img.shields.io/badge/5%20PRs%20MERGED-KESTRA-1F232C?style=for-the-badge&logo=github&logoColor=200062&labelColor=CDC5FF)](https://github.com/search?q=org:kestra-io+author:Yash-2003P+is:pr+is:merged&type=pullrequests)

#### 🚀 Kestra (`kestra-io/kestra`) — Merged Pull Requests

- **refactor(executions): replace explicit any in ExecutionRoot.vue and useExecutionRoot.ts**
  ([#20417](https://github.com/kestra-io/kestra/pull/20417)) — removed the two explicit `any` types on
  the execution root page, finishing [#20332](https://github.com/kestra-io/kestra/issues/20332).
  `useExecutionRoot.follow()` was passing the whole `route.params` object into
  `followExecution({id})`, leaving `namespace`/`flowId` as dead weight hidden by a cast; it now
  passes the execution `id` alone. `ExecutionRoot.vue` also drops the cast on `routeInfo` before
  `useRouteContext`, removing both files from `ui/scripts/explicit-any/baseline.json`.
- **refactor(ui): replace the text-success Bootstrap utility in AddTriggerModal.vue**
  ([#21145](https://github.com/kestra-io/kestra/pull/21145)) — swapped a Bootstrap utility class for
  the Kestra design system's `--ks-*` token.
- **refactor(ui): replace Bootstrap utility classes in TaskRunLine.vue**
  ([#22430](https://github.com/kestra-io/kestra/pull/22430)) — closed
  [#21015](https://github.com/kestra-io/kestra/issues/21015) by migrating all 13 Bootstrap utility
  classes (`d-none`, `d-md-inline-block`, `flex-grow-1`, `me-1`, `fw-bold`) to scoped SCSS backed
  by `--ks-*` tokens, verified across light/dark themes with `check:types`, `test:unit`, `lint`, and
  `check:ts-any`.
- **[Kestra PR #4 title]** ([#PR_NUM](https://github.com/kestra-io/kestra/pull/PR_NUM)) — [1–2 line summary of what changed].
- **[Kestra PR #5 title]** ([#PR_NUM](https://github.com/kestra-io/kestra/pull/PR_NUM)) — [1–2 line summary of what changed].

#### 🧩 Other Repositories & Community Work

- **🐳 [docker/model-runner](https://github.com/docker/model-runner)** —
  **cli: hint when install-runner options are ignored**
  ([#938](https://github.com/docker/model-runner/pull/938), shipped in `dmr-v0.1.0`) — resolved
  [#907](https://github.com/docker/model-runner/issues/907) where `install-runner` returned early on
  an already-running runner container and silently dropped requested `--backend`/`--gpu` flags;
  added a CLI hint pointing users to `reinstall-runner` along with unit tests.
- **🪸 [withcoral/coral](https://github.com/withcoral/coral)** —
  **[PR title / source spec]** ([#PR_NUM](https://github.com/withcoral/coral/pull/PR_NUM)) — built
  during the *Pirates of the Coral-bean* hackathon around Coral's local SQL execution layer for AI
  agents.
- **🧪 Research & Developer Tooling Issues / Triage** —
  proposed local-first Mermaid/UML diagram rendering in
  [alphaXiv/OpenResearch#430](https://github.com/alphaXiv/OpenResearch/issues/430), debugged
  multi-GPU DDP `device_map` conflicts and proposed remote GPU/LFM2.5 support in
  [unslothai/unsloth](https://github.com/unslothai/unsloth)
  ([#3942](https://github.com/unslothai/unsloth/issues/3942),
  [#4929](https://github.com/unslothai/unsloth/issues/4929)), and filed release/docs alignment
  updates in [sandbox-quantum/switch#1923](https://github.com/sandbox-quantum/switch/issues/1923).

---

### 🔬 AI/ML & Paper Reproductions (Hugging Face)

- **[Yashp2003/chandra-ocr-2-ggufs](https://huggingface.co/Yashp2003/chandra-ocr-2-ggufs)** —
  quantized the 5B Qwen3.5-based Chandra OCR 2 VLM to `UD-Q2_K_XL` (2.56 GB) and `UD-Q4_K_XL`
  (3.43 GB) GGUF formats for local `llama.cpp` / OpenAI-compatible document-to-Markdown/JSON OCR.
- **Paper Reproductions ([Yashp2003 Spaces](https://huggingface.co/Yashp2003/spaces))** — active
  contributor under *ICML 2026 Agent Reproductions* and *NeurIPS 2026 ML Intern Reproductions*
  (20 Spaces, 24 artifact buckets), validating paper claims and evaluation artifacts across models
  such as *HECTOR*, *RulePlanner*, *WildCat*, and *SWE-bench Pro*.

---

### 📦 Featured Projects

- **🐧 [linux-infra-intern-lab](https://github.com/Yash-2003P/linux-infra-intern-lab)** — idempotent
  Bash provisioning and hardening lab for Ubuntu 22.04/24.04 LTS VMs. Sets up operational users,
  deploys a Python standard-library service behind Nginx (`:80` → `127.0.0.1:8080`), manages
  scheduled maintenance via `systemd` units/timers, enforces SSH/UFW/fail2ban rules, and validates
  pre- and post-reboot state via `validate.sh` (with Ansible, Docker, monitoring, and rollback modules).
- **🦎 [LeapAI-Assist](https://github.com/Yash-2003P/LeapAI-Assist)** — local-first AI onboarding
  assistant for openSUSE Leap (version-aware for YaST on Leap 15.x and Cockpit/Agama on Leap 16+).
  Runs air-gapped in rootless Podman via `systemd` user services within a ~1.1–1.3 GB RAM footprint
  using `LFM2.5-1.2B-Instruct` on `llama.cpp`, KV-cache tuning, and vectorless `PageIndex` RAG.
- **📅 [College-Appointment-System](https://github.com/Yash-2003P/College-Appointment-System)** —
  role-based Node.js/Express scheduling API with JWT authentication (`student`/`professor` roles),
  `bcryptjs`, Helmet, Morgan, Mongoose schemas, Jest tests, and MongoDB / Amazon DocumentDB
  deployment on EC2.
- **📚 [mal_rag](https://github.com/Yash-2003P/mal_rag)** — [1-line summary of your Python RAG project].

---

### ⚙️ Stack

![RHEL](https://img.shields.io/badge/RHEL-1F232C?style=flat-square&logo=redhat&logoColor=EE0000)
![Ubuntu](https://img.shields.io/badge/Ubuntu-1F232C?style=flat-square&logo=ubuntu&logoColor=E95420)
![Ansible](https://img.shields.io/badge/Ansible-1F232C?style=flat-square&logo=ansible&logoColor=EE0000)
![Bash](https://img.shields.io/badge/Bash-1F232C?style=flat-square&logo=gnubash&logoColor=4EAA25)
![Docker](https://img.shields.io/badge/Docker-1F232C?style=flat-square&logo=docker&logoColor=2496ED)
![Podman](https://img.shields.io/badge/Podman-1F232C?style=flat-square&logo=podman&logoColor=892CA0)
![Nginx](https://img.shields.io/badge/Nginx-1F232C?style=flat-square&logo=nginx&logoColor=009639)
![Vue 3](https://img.shields.io/badge/Vue_3-1F232C?style=flat-square&logo=vuedotjs&logoColor=4FC08D)
![TypeScript](https://img.shields.io/badge/TypeScript-1F232C?style=flat-square&logo=typescript&logoColor=3178C6)
![Node.js](https://img.shields.io/badge/Node.js-1F232C?style=flat-square&logo=nodedotjs&logoColor=339933)
![Python](https://img.shields.io/badge/Python-1F232C?style=flat-square&logo=python&logoColor=3776AB)
![Go](https://img.shields.io/badge/Go-1F232C?style=flat-square&logo=go&logoColor=00ADD8)
![Rust](https://img.shields.io/badge/Rust-1F232C?style=flat-square&logo=rust&logoColor=DEA584)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-1F232C?style=flat-square&logo=postgresql&logoColor=4169E1)
![MongoDB](https://img.shields.io/badge/MongoDB-1F232C?style=flat-square&logo=mongodb&logoColor=47A248)

* **Systems & Infra:** RHEL, Ubuntu, openSUSE Leap, Ansible, Bash, `systemd`, Nginx, UFW, Docker, Podman (rootless), AWS EC2 / DocumentDB.
* **Kestra Stack:** Java 25, Micronaut, jOOQ, Gradle, JUnit 5, AssertJ; Vue 3, TypeScript, Vite, Pinia, Vitest, Playwright; H2, PostgreSQL, MySQL.
* **Languages & AI Tooling:** Python, Node.js/Express, Go, Rust, `llama.cpp`, GGUF quantization, Unsloth.
