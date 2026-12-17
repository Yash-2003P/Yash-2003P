<div align="center">

<h1>Yasharth Panwar</h1>

<p>
  <strong>RHCSA &amp; RHCE Certified Linux / DevOps Engineer</strong> &middot;
  Open-Source Contributor &amp; Local VLM/OCR Tooling
</p>

<p>
  <a href="https://github.com/Yash-2003P">
    <img src="https://img.shields.io/badge/GitHub-Yash--2003P-1F232C?style=flat-square&logo=github&logoColor=FFFFFF" alt="GitHub" />
  </a>
  <a href="https://huggingface.co/Yashp2003">
    <img src="https://img.shields.io/badge/Hugging_Face-Yashp2003-1F232C?style=flat-square&logo=huggingface&logoColor=FFD21E" alt="Hugging Face" />
  </a>
  <img src="https://img.shields.io/badge/Red_Hat-RHCSA_%7C_RHCE-1F232C?style=flat-square&logo=redhat&logoColor=EE0000" alt="RHCSA and RHCE" />
  <a href="https://github.com/search?q=org:kestra-io+author:Yash-2003P+is:pr+is:merged&type=pullrequests">
    <img src="https://img.shields.io/badge/5%20PRs%20MERGED-KESTRA-1F232C?style=flat-square&logo=github&logoColor=200062&labelColor=CDC5FF" alt="Kestra 5 Merged PRs" />
  </a>
</p>

</div>

---

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>Systems &amp; Infrastructure</strong><br />
      Idempotent RHEL / Ubuntu provisioning, Ansible, Bash, <code>systemd</code> units &amp; timers, Nginx reverse proxying, UFW / fail2ban hardening, rootless Podman, Docker, and AWS EC2 / DocumentDB.
    </td>
    <td width="50%" valign="top">
      <strong>Open Source &amp; Local AI</strong><br />
      Frontend TypeScript / design-token migrations in Kestra (Vue 3), Go CLI fixes in Docker Model Runner, GGUF quantization for local OCR VLMs, and ICML / NeurIPS 2026 paper reproductions.
    </td>
  </tr>
</table>

---

### Open Source Contributions

<p>
  <a href="https://github.com/search?q=org:kestra-io+author:Yash-2003P+is:pr+is:merged&type=pullrequests">
    <img src="https://img.shields.io/badge/5%20PRs%20MERGED-KESTRA-1F232C?style=for-the-badge&logo=github&logoColor=200062&labelColor=CDC5FF" alt="5 PRs Merged in Kestra" />
  </a>
</p>

| Repository | Scope | Reference | Status |
| :--- | :--- | :--- | :--- |
| **[kestra-io/kestra](https://github.com/kestra-io/kestra)** | Execution-root `explicit-any` cleanup &amp; UI token migrations | [#20417](https://github.com/kestra-io/kestra/pull/20417), [#21145](https://github.com/kestra-io/kestra/pull/21145), [#22430](https://github.com/kestra-io/kestra/pull/22430), [#PR4](https://github.com/kestra-io/kestra/pull/PR_NUM), [#PR5](https://github.com/kestra-io/kestra/pull/PR_NUM) | 5 Merged |
| **[docker/model-runner](https://github.com/docker/model-runner)** | CLI hint when `install-runner` skips flags on running containers | [#938](https://github.com/docker/model-runner/pull/938) (closes [#907](https://github.com/docker/model-runner/issues/907)) | Merged (`dmr-v0.1.0`) |
| **[withcoral/coral](https://github.com/withcoral/coral)** | AI agent SQL execution layer (*Pirates of the Coral-bean*) | [#PR_NUM](https://github.com/withcoral/coral/pull/PR_NUM) | Hackathon / OSS |
| **[unslothai/unsloth](https://github.com/unslothai/unsloth)** &amp; **[unsloth-zoo](https://github.com/unslothai/unsloth-zoo)** | Multi-GPU DDP `device_map` triage, Windows Studio &amp; roadmap | [#3942](https://github.com/unslothai/unsloth/issues/3942), [#4890](https://github.com/unslothai/unsloth/issues/4890), [#4929](https://github.com/unslothai/unsloth/issues/4929), [zoo#391](https://github.com/unslothai/unsloth-zoo/issues/391) | Contributor / Triage |
| **[alphaXiv/OpenResearch](https://github.com/alphaXiv/OpenResearch)** | Local-first Mermaid diagram tool-call spec &amp; rendering PRs | [#430](https://github.com/alphaXiv/OpenResearch/issues/430) (PRs `#519`, `#520`) | Issue / PR |
| **[sandbox-quantum/switch](https://github.com/sandbox-quantum/switch)** | README release build version &amp; community link alignment | [#1923](https://github.com/sandbox-quantum/switch/issues/1923) | Issue |

<details>
<summary><strong>Expand technical notes: Kestra (5 merged) &amp; Docker Model Runner</strong></summary>

* **`refactor(executions): replace explicit any in ExecutionRoot.vue and useExecutionRoot.ts`** ([#20417](https://github.com/kestra-io/kestra/pull/20417)) — closed [#20332](https://github.com/kestra-io/kestra/issues/20332); passed only `id` into `followExecution({id})` instead of `route.params`, dropped the cast on `routeInfo` before `useRouteContext`, and removed both files from `ui/scripts/explicit-any/baseline.json`.
* **`refactor(ui): replace the text-success Bootstrap utility in AddTriggerModal.vue`** ([#21145](https://github.com/kestra-io/kestra/pull/21145)) — replaced the Bootstrap color utility class with the design system's `--ks-*` token.
* **`refactor(ui): replace Bootstrap utility classes in TaskRunLine.vue`** ([#22430](https://github.com/kestra-io/kestra/pull/22430)) — closed [#21015](https://github.com/kestra-io/kestra/issues/21015) by migrating all 13 Bootstrap utility classes (`d-none`, `d-md-inline-block`, `flex-grow-1`, `me-1`, `fw-bold`) to scoped SCSS backed by `--ks-*` tokens, verified across light/dark themes with `check:types`, `test:unit`, `lint`, and `check:ts-any`.
* **[Kestra PR #4 title]** ([#PR_NUM](https://github.com/kestra-io/kestra/pull/PR_NUM)) — [1–2 line summary of what changed].
* **[Kestra PR #5 title]** ([#PR_NUM](https://github.com/kestra-io/kestra/pull/PR_NUM)) — [1–2 line summary of what changed].
* **`cli: hint when install-runner options are ignored`** ([docker/model-runner#938](https://github.com/docker/model-runner/pull/938)) — added a CLI warning directing users to `reinstall-runner` when an already-running container skips `--backend`/`--gpu` flags, with unit test coverage.

</details>

---

### Hugging Face &amp; Local AI ([Yashp2003](https://huggingface.co/Yashp2003))

<p>
  <a href="https://huggingface.co/Yashp2003/models"><img src="https://img.shields.io/badge/Models-4-1F232C?style=flat-square&logo=huggingface&logoColor=FFD21E" alt="4 Models" /></a>
  <a href="https://huggingface.co/Yashp2003/datasets"><img src="https://img.shields.io/badge/Datasets-4-1F232C?style=flat-square&logo=huggingface&logoColor=FFD21E" alt="4 Datasets" /></a>
  <a href="https://huggingface.co/Yashp2003/spaces"><img src="https://img.shields.io/badge/Spaces-20-1F232C?style=flat-square&logo=huggingface&logoColor=FFD21E" alt="20 Spaces" /></a>
  <a href="https://huggingface.co/Yashp2003/buckets"><img src="https://img.shields.io/badge/Buckets-24-1F232C?style=flat-square&logo=huggingface&logoColor=FFD21E" alt="24 Buckets" /></a>
</p>

* **[Yashp2003/chandra-ocr-2-ggufs](https://huggingface.co/Yashp2003/chandra-ocr-2-ggufs)** — quantized the 5B Qwen3.5-architecture Chandra OCR 2 VLM (`UD-Q2_K_XL` at `2.56 GB`, `UD-Q4_K_XL` at `3.43 GB`) for local `llama.cpp` OpenAI-compatible inference.
* **Paper Reproductions** — active under **ICML 2026 Agent Reproductions** and **NeurIPS 2026 ML Intern Reproductions** (`20` Trackio logbook Spaces, `24` artifact buckets).

<details>
<summary><strong>Inspect selected reproduction Spaces &amp; artifacts</strong></summary>

* **[RulePlanner](https://huggingface.co/spaces/Yashp2003/repro-ruleplanner-paper)** — reinforcement learning logs for 3D floorplanning design rules.
* **[WildCat](https://huggingface.co/spaces/Yashp2003/repro-wildcat-near-linear-attention-in-theory-and-practice)** — near-linear attention verification logs and traces.
* **[HECTOR](https://huggingface.co/spaces/Yashp2003/repro-hector-hybrid-editable-compositional-object-references-for-video-generation)** — component-level verification (`3/5` claims pass, `2` partial at T4 toy scale) with `GATE_REPORT.json` artifacts.
* **[Parameter-Masked Decoupled Optimization](https://huggingface.co/spaces/Yashp2003/repro-parameter-masked-decoupled-optimization-for-cross-domain-class-incremental-learning)** — cross-domain class-incremental learning logbook.
* **Datasets &amp; Verification Artifacts** — [`swe-bench-pro-deep-verify`](https://huggingface.co/datasets/Yashp2003/swe-bench-pro-deep-verify), [`hyenadna-eqtl-script`](https://huggingface.co/datasets/Yashp2003/hyenadna-eqtl-script), [`fpqa-job-scripts`](https://huggingface.co/datasets/Yashp2003/fpqa-job-scripts).

</details>

---

### Selected Projects

| Project | Stack | Summary |
| :--- | :--- | :--- |
| **[linux-infra-intern-lab](https://github.com/Yash-2003P/linux-infra-intern-lab)** | Shell, Ansible, Docker | Idempotent Ubuntu 22.04/24.04 baseline: operational users, Python stdlib service behind Nginx (`:80` &rarr; `:8080`), `systemd` units/timers, SSH/UFW/fail2ban hardening, and `validate.sh` verification. |
| **[LeapAI-Assist](https://github.com/Yash-2003P/LeapAI-Assist)** | Python, Podman, `llama.cpp` | Air-gapped openSUSE Leap (15.x YaST &amp; 16+ Cockpit/Agama) assistant running in rootless Podman (`~1.1-1.3 GB` RAM) with `LFM2.5-1.2B-Instruct` and `PageIndex` RAG. |
| **[College-Appointment-System](https://github.com/Yash-2003P/College-Appointment-System)** | Node.js, Express, MongoDB | JWT RBAC (`student`/`professor`) scheduling API with `bcryptjs`, Helmet, Morgan, Mongoose, Jest tests, and EC2 + DocumentDB deployment notes. |
| **[mal_rag](https://github.com/Yash-2003P/mal_rag)** | Python | [1-line summary of your Python RAG project]. |

---

### Technical Stack

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=redhat,ubuntu,linux,ansible,bash,docker,nginx,aws,git,java,gradle,vue&perline=12&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=redhat,ubuntu,linux,ansible,bash,docker,nginx,aws,git,java,gradle,vue&perline=12&theme=light" />
    <img src="https://skillicons.dev/icons?i=redhat,ubuntu,linux,ansible,bash,docker,nginx,aws,git,java,gradle,vue&perline=12&theme=dark" alt="Systems and Infrastructure Stack" />
  </picture>
  <br />
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=ts,vite,pinia,vitest,nodejs,py,go,rust,postgres,mongodb,mysql&perline=11&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=ts,vite,pinia,vitest,nodejs,py,go,rust,postgres,mongodb,mysql&perline=11&theme=light" />
    <img src="https://skillicons.dev/icons?i=ts,vite,pinia,vitest,nodejs,py,go,rust,postgres,mongodb,mysql&perline=11&theme=dark" alt="Application, Data and Systems Languages" />
  </picture>
</div>

<br />

| Area | Technologies |
| :--- | :--- |
| **Linux &amp; Infra** | RHEL, Ubuntu, openSUSE Leap, Ansible, Bash, `systemd`, Nginx, UFW, fail2ban, Docker, rootless Podman, AWS EC2 / DocumentDB |
| **Kestra Stack** | Java 25, Micronaut, jOOQ, Gradle, JUnit 5, AssertJ &middot; Vue 3, TypeScript, Vite, Pinia, Vitest, Playwright &middot; H2, PostgreSQL, MySQL |
| **Languages &amp; AI** | Python, Node.js/Express, Go, Rust, `llama.cpp`, GGUF quantization, Unsloth |
