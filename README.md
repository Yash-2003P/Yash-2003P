<div align="center">

<h1>Yash Pawar</h1>

<p>
  <strong>RHCSA &amp; RHCE Certified Linux &amp; DevOps Engineer</strong> &middot;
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
  <a href="https://github.com/search?q=is%3Apr+author%3AYash-2003P+org%3Akestra-io+is%3Amerged&type=pullrequests">
    <img src="https://img.shields.io/badge/5%20PRs%20MERGED-KESTRA-1F232C?style=flat-square&logo=github&logoColor=200062&labelColor=CDC5FF" alt="Kestra 5 Merged PRs" />
  </a>
</p>

</div>

---

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>Systems &amp; Infrastructure</strong><br />
      RHEL and Ubuntu provisioning via Ansible and Bash, <code>systemd</code> services/timers, Nginx reverse proxying, UFW/fail2ban hardening, rootless Podman, Docker, and AWS EC2 + DocumentDB.
    </td>
    <td width="50%" valign="top">
      <strong>Open Source &amp; Local AI</strong><br />
      Java/KVM microVM plugin tasks, Vue 3 / TypeScript test and design-token work in Kestra, Go CLI diagnostics in Docker Model Runner, and GGUF quantization for local OCR VLMs.
    </td>
  </tr>
</table>

---

### Merged Pull Requests

<p>
  <a href="https://github.com/search?q=is%3Apr+author%3AYash-2003P+org%3Akestra-io+is%3Amerged&type=pullrequests">
    <img src="https://img.shields.io/badge/5%20PRs%20MERGED-KESTRA-1F232C?style=for-the-badge&logo=github&logoColor=200062&labelColor=CDC5FF" alt="5 PRs Merged in Kestra" />
  </a>
</p>

| Repository | PR | Scope | Summary |
| :--- | :--- | :--- | :--- |
| **[kestra-io/plugin-docker](https://github.com/kestra-io/plugin-docker)** | **[#188](https://github.com/kestra-io/plugin-docker/pull/188)** | `feat(sandbox)` | Added the Docker Sandboxes (`sbx`) task (`#181`) to run agents and commands inside isolated KVM microVMs via headless `sbx create -> exec -> rm --force`, scoped network policy/secrets, exit cleanup, and unit tests. |
| **[kestra-io/kestra](https://github.com/kestra-io/kestra)** | **[#21794](https://github.com/kestra-io/kestra/pull/21794)** | `test(design-system)` | Added Vitest coverage (`useInputAttrs.test.ts`, `#21300`) verifying `data-*`/`aria-*` forwarding (excluding `aria-label`), falsy attribute filtering, `pickerAttrs()`, attribute removal on updates, and empty-host safety. |
| **[kestra-io/kestra](https://github.com/kestra-io/kestra)** | **[#21716](https://github.com/kestra-io/kestra/pull/21716)** | `test(ui)` | Added Vitest coverage (`usePosthog.spec.ts`, `#21311`) verifying `trackSetupEvent` stays silent when anonymous tracking or UID is absent, forwards setup payloads, conditionally attaches `userFormData`, and merges `additionalData`. |
| **[kestra-io/kestra](https://github.com/kestra-io/kestra)** | **[#21145](https://github.com/kestra-io/kestra/pull/21145)** | `refactor(ui)` | Closed `#21027` by replacing the remaining `text-success` Bootstrap utility class on the copied-state `CheckIcon` in `AddTriggerModal.vue` with a scoped `success-icon` class backed by `--ks-text-success`. |
| **[kestra-io/kestra](https://github.com/kestra-io/kestra)** | **[#20417](https://github.com/kestra-io/kestra/pull/20417)** | `refactor(executions)` | Closed `#20332` by removing both explicit `any` casts in `ExecutionRoot.vue` and `useExecutionRoot.ts`, passing execution `id` alone into `followExecution({id})` and clearing both files from `ui/scripts/explicit-any/`. |
| **[docker/model-runner](https://github.com/docker/model-runner)** | **[#938](https://github.com/docker/model-runner/pull/938)** | `cli` (`dmr-v0.1.0`) | Closed `#907` by adding a CLI hint directing users to `reinstall-runner` when `install-runner` returns early on an already-running container instead of silently skipping `--backend`/`--gpu` flags, with unit tests. |

---

### Hugging Face Models ([Yashp2003](https://huggingface.co/Yashp2003))

| Model | Base / Architecture | Details |
| :--- | :--- | :--- |
| **[Yashp2003/chandra-ocr-2-ggufs](https://huggingface.co/Yashp2003/chandra-ocr-2-ggufs)** | `datalab-to/chandra-ocr-2` (`5B`, `qwen35`) | Quantized to `UD-Q2_K_XL` (`2.56 GB`) and `UD-Q4_K_XL` (`3.43 GB`) GGUF with `imatrix` for `llama.cpp`, OpenClaw, and Lemonade local OpenAI-compatible OCR inference. |
| **[Yashp2003/chandra-ocr-2-Dynamic-GGUF](https://huggingface.co/Yashp2003/chandra-ocr-2-Dynamic-GGUF)** | `datalab-to/chandra-ocr-2` (`5B`, `qwen35`) | Dynamic GGUF quantizations of Chandra OCR 2 for local document-to-Markdown/JSON extraction. |

---

### Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/Yash-2003P/linux-infra-intern-lab">linux-infra-intern-lab</a></strong> &middot; <code>Shell &middot; Ansible &middot; Docker</code><br />
      Idempotent Ubuntu 22.04/24.04 server baseline: users, Python stdlib service behind Nginx (<code>:80</code> &rarr; <code>:8080</code>), <code>systemd</code> timers, SSH/UFW/fail2ban hardening, and <code>validate.sh</code> checks.
    </td>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/Yash-2003P/LeapAI-Assist">LeapAI-Assist</a></strong> &middot; <code>Python &middot; Podman &middot; llama.cpp</code><br />
      Air-gapped openSUSE Leap (15.x YaST &amp; 16+ Cockpit/Agama) assistant running in rootless Podman (<code>~1.1-1.3 GB</code> RAM) with <code>LFM2.5-1.2B-Instruct</code> and <code>PageIndex</code> RAG.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/Yash-2003P/College-Appointment-System">College-Appointment-System</a></strong> &middot; <code>Node.js &middot; Express &middot; MongoDB</code><br />
      Role-based JWT scheduling API (<code>student</code>/<code>professor</code>) with <code>bcryptjs</code>, Helmet, Mongoose, Jest tests, and EC2 + DocumentDB deployment notes.
    </td>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/Yash-2003P/mal_rag">mal_rag</a></strong> &middot; <code>Python</code><br />
      Python Retrieval-Augmented Generation repository.
    </td>
  </tr>
</table>

---

### Tech Stack

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=redhat,ubuntu,linux,ansible,bash,docker,nginx,aws,git,java,gradle,vue&perline=12&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=redhat,ubuntu,linux,ansible,bash,docker,nginx,aws,git,java,gradle,vue&perline=12&theme=light" />
    <img src="https://skillicons.dev/icons?i=redhat,ubuntu,linux,ansible,bash,docker,nginx,aws,git,java,gradle,vue&perline=12&theme=dark" alt="Infrastructure and Backend Icons" />
  </picture>
  <br />
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=ts,vite,pinia,vitest,nodejs,py,go,rust,postgres,mongodb,mysql&perline=11&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=ts,vite,pinia,vitest,nodejs,py,go,rust,postgres,mongodb,mysql&perline=11&theme=light" />
    <img src="https://skillicons.dev/icons?i=ts,vite,pinia,vitest,nodejs,py,go,rust,postgres,mongodb,mysql&perline=11&theme=dark" alt="Frontend, Languages and Database Icons" />
  </picture>
</div>

<details>
<summary><strong>Expand full stack list</strong></summary>

* **Systems &amp; Infra:** RHEL, Ubuntu, openSUSE Leap, Ansible, Bash, `systemd`, Nginx, UFW, fail2ban, Docker, Docker Sandboxes (`sbx` / KVM), rootless Podman, AWS EC2 / DocumentDB.
* **Kestra &amp; App Stack:** Java 25, Micronaut, jOOQ, Gradle, JUnit 5, AssertJ &middot; Vue 3, TypeScript, Vite, Pinia, Vitest, Playwright &middot; Node.js/Express &middot; H2, PostgreSQL, MySQL, MongoDB.
* **Languages &amp; Local AI:** Python, Go, Rust, `llama.cpp`, GGUF quantization.

</details>
