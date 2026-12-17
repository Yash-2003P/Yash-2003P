<div align="center">

<h2>RHCSA &amp; RHCE Certified Linux &amp; DevOps Engineer</h2>

<p>
  Systems Automation &middot; Open-Source Engineering &middot; Local VLM &amp; OCR Tooling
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

<hr />

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <strong>Systems &amp; Infrastructure</strong><br />
      Idempotent RHEL and Ubuntu provisioning with Ansible and Bash, <code>systemd</code> services/timers, Nginx reverse proxying, UFW/fail2ban hardening, rootless Podman, Docker, and AWS EC2 + DocumentDB.
    </td>
    <td width="50%" valign="top">
      <strong>Open Source &amp; Local AI</strong><br />
      Java/KVM microVM tasks, Vue 3/TypeScript unit tests and design-token refactors in Kestra, Go CLI diagnostics in Docker Model Runner, and GGUF quantization for local OCR VLMs.
    </td>
  </tr>
</table>

<hr />

<h3>Merged Pull Requests</h3>

<p>
  <a href="https://github.com/search?q=is%3Apr+author%3AYash-2003P+org%3Akestra-io+is%3Amerged&type=pullrequests">
    <img src="https://img.shields.io/badge/5%20PRs%20MERGED-KESTRA-1F232C?style=for-the-badge&logo=github&logoColor=200062&labelColor=CDC5FF" alt="5 PRs Merged in Kestra" />
  </a>
</p>

<table width="100%">
  <thead>
    <tr>
      <th align="left">Repository</th>
      <th align="left">PR</th>
      <th align="left">Scope</th>
      <th align="left">Summary</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong><a href="https://github.com/kestra-io/plugin-docker">kestra-io/plugin-docker</a></strong></td>
      <td><strong><a href="https://github.com/kestra-io/plugin-docker/pull/188">#188</a></strong></td>
      <td><code>feat(sandbox)</code></td>
      <td>Added the Docker Sandboxes (<code>sbx</code>) task (<code>#181</code>) to run agents and commands inside isolated KVM microVMs via headless <code>sbx create -&gt; exec -&gt; rm --force</code>, per-sandbox network policy/secrets, exit cleanup, and unit tests.</td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/kestra-io/kestra">kestra-io/kestra</a></strong></td>
      <td><strong><a href="https://github.com/kestra-io/kestra/pull/21794">#21794</a></strong></td>
      <td><code>test(design-system)</code></td>
      <td>Added Vitest coverage (<code>useInputAttrs.test.ts</code>, <code>#21300</code>) verifying <code>data-*</code>/<code>aria-*</code> attribute forwarding (excluding <code>aria-label</code>), falsy filtering, <code>pickerAttrs()</code>, update cleanup, and empty-host safety.</td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/kestra-io/kestra">kestra-io/kestra</a></strong></td>
      <td><strong><a href="https://github.com/kestra-io/kestra/pull/21716">#21716</a></strong></td>
      <td><code>test(ui)</code></td>
      <td>Added Vitest coverage (<code>usePosthog.spec.ts</code>, <code>#21311</code>) verifying <code>trackSetupEvent</code> stays silent without tracking or UID, forwards setup payloads, conditionally attaches <code>userFormData</code>, and merges <code>additionalData</code>.</td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/kestra-io/kestra">kestra-io/kestra</a></strong></td>
      <td><strong><a href="https://github.com/kestra-io/kestra/pull/21145">#21145</a></strong></td>
      <td><code>refactor(ui)</code></td>
      <td>Closed <code>#21027</code> by replacing the remaining Bootstrap <code>text-success</code> utility class on the copied-state <code>CheckIcon</code> in <code>AddTriggerModal.vue</code> with a scoped <code>success-icon</code> class using <code>--ks-text-success</code>.</td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/kestra-io/kestra">kestra-io/kestra</a></strong></td>
      <td><strong><a href="https://github.com/kestra-io/kestra/pull/20417">#20417</a></strong></td>
      <td><code>refactor(executions)</code></td>
      <td>Closed <code>#20332</code> by removing both explicit <code>any</code> casts in <code>ExecutionRoot.vue</code> and <code>useExecutionRoot.ts</code>, passing execution <code>id</code> alone to <code>followExecution({id})</code> and clearing both files from <code>ui/scripts/explicit-any/</code>.</td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/docker/model-runner">docker/model-runner</a></strong></td>
      <td><strong><a href="https://github.com/docker/model-runner/pull/938">#938</a></strong></td>
      <td><code>cli</code> (<code>dmr-v0.1.0</code>)</td>
      <td>Closed <code>#907</code> by adding a CLI hint directing users to <code>reinstall-runner</code> when <code>install-runner</code> returns early on a running container instead of silently ignoring <code>--backend</code>/<code>--gpu</code> flags, with unit tests.</td>
    </tr>
  </tbody>
</table>

<hr />

<h3>Hugging Face Models (<a href="https://huggingface.co/Yashp2003">Yashp2003</a>)</h3>

<table width="100%">
  <thead>
    <tr>
      <th align="left">Model</th>
      <th align="left">Base / Architecture</th>
      <th align="left">Details</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong><a href="https://huggingface.co/Yashp2003/chandra-ocr-2-ggufs">Yashp2003/chandra-ocr-2-ggufs</a></strong></td>
      <td><code>datalab-to/chandra-ocr-2</code> (<code>5B</code>, <code>qwen35</code>)</td>
      <td>Quantized to <code>UD-Q2_K_XL</code> (<code>2.56 GB</code>) and <code>UD-Q4_K_XL</code> (<code>3.43 GB</code>) GGUFs with <code>imatrix</code> for <code>llama.cpp</code>, OpenClaw, and Lemonade local OpenAI-compatible OCR inference.</td>
    </tr>
    <tr>
      <td><strong><a href="https://huggingface.co/Yashp2003/chandra-ocr-2-Dynamic-GGUF">Yashp2003/chandra-ocr-2-Dynamic-GGUF</a></strong></td>
      <td><code>datalab-to/chandra-ocr-2</code> (<code>5B</code>, <code>qwen35</code>)</td>
      <td>Dynamic GGUF quantizations of Chandra OCR 2 for local document-to-Markdown and JSON extraction.</td>
    </tr>
  </tbody>
</table>

<hr />

<h3>Projects</h3>

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/Yash-2003P/linux-infra-intern-lab">linux-infra-intern-lab</a></strong> &middot; <kbd>Shell</kbd> <kbd>Ansible</kbd> <kbd>Docker</kbd><br /><br />
      Idempotent Ubuntu 22.04/24.04 server baseline: operational users, Python stdlib service behind Nginx (<code>:80</code> &rarr; <code>:8080</code>), <code>systemd</code> timers, SSH/UFW/fail2ban hardening, and <code>validate.sh</code> checks.
    </td>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/Yash-2003P/LeapAI-Assist">LeapAI-Assist</a></strong> &middot; <kbd>Python</kbd> <kbd>Podman</kbd> <kbd>llama.cpp</kbd><br /><br />
      Air-gapped openSUSE Leap (15.x YaST &amp; 16+ Cockpit/Agama) onboarding assistant running in rootless Podman (<code>~1.1-1.3 GB</code> RAM) using <code>LFM2.5-1.2B-Instruct</code> and <code>PageIndex</code> RAG.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/Yash-2003P/College-Appointment-System">College-Appointment-System</a></strong> &middot; <kbd>Node.js</kbd> <kbd>Express</kbd> <kbd>MongoDB</kbd><br /><br />
      Role-based JWT scheduling API (<code>student</code>/<code>professor</code>) with <code>bcryptjs</code>, Helmet, Mongoose, Jest tests, and EC2 + DocumentDB deployment notes.
    </td>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/Yash-2003P/mal_rag">mal_rag</a></strong> &middot; <kbd>Python</kbd><br /><br />
      Python Retrieval-Augmented Generation repository.
    </td>
  </tr>
</table>

<hr />

<h3>Tech Stack</h3>

<table width="100%">
  <thead>
    <tr>
      <th align="center" width="33%">Systems &amp; Infra</th>
      <th align="center" width="34%">Kestra &amp; Web</th>
      <th align="center" width="33%">Languages &amp; Data</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center" valign="top">
        <p>
          <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/redhat/redhat-original.svg" width="30" height="30" alt="Red Hat" />
          <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/ubuntu/ubuntu-plain.svg" width="30" height="30" alt="Ubuntu" />
          <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/linux/linux-original.svg" width="30" height="30" alt="Linux" />
          <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/docker/docker-original.svg" width="30" height="30" alt="Docker" />
          <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nginx/nginx-original.svg" width="30" height="30" alt="Nginx" />
          <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/git/git-original.svg" width="30" height="30" alt="Git" />
        </p>
        <code>RHEL</code> &middot; <code>Ubuntu</code> &middot; <code>openSUSE</code><br />
        <code>Ansible</code> &middot; <code>Bash</code> &middot; <code>systemd</code><br />
        <code>Docker</code> &middot; <code>Podman</code> &middot; <code>Nginx</code> &middot; <code>AWS</code>
      </td>
      <td align="center" valign="top">
        <p>
          <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/java/java-original.svg" width="30" height="30" alt="Java" />
          <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/vuejs/vuejs-original.svg" width="30" height="30" alt="Vue 3" />
          <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="30" height="30" alt="TypeScript" />
          <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nodejs/nodejs-original.svg" width="30" height="30" alt="Node.js" />
        </p>
        <code>Java 25</code> &middot; <code>Micronaut</code> &middot; <code>jOOQ</code> &middot; <code>Gradle</code><br />
        <code>Vue 3</code> &middot; <code>TypeScript</code> &middot; <code>Pinia</code> &middot; <code>Vitest</code><br />
        <code>Node.js</code> &middot; <code>Express</code> &middot; <code>Playwright</code>
      </td>
      <td align="center" valign="top">
        <p>
          <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" width="30" height="30" alt="Python" />
          <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/go/go-original-wordmark.svg" width="30" height="30" alt="Go" />
          <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/postgresql/postgresql-original.svg" width="30" height="30" alt="PostgreSQL" />
          <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/mysql/mysql-original.svg" width="30" height="30" alt="MySQL" />
          <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/mongodb/mongodb-original.svg" width="30" height="30" alt="MongoDB" />
        </p>
        <code>Python</code> &middot; <code>Go</code> &middot; <code>Rust</code><br />
        <code>PostgreSQL</code> &middot; <code>MySQL</code> &middot; <code>MongoDB</code><br />
        <code>llama.cpp</code> &middot; <code>GGUF</code>
      </td>
    </tr>
  </tbody>
</table>

<details>
  <summary><strong>Quick summary of tools &amp; environments</strong></summary>
  <p>
    <strong>Linux &amp; Cloud:</strong> RHEL, Ubuntu 22.04/24.04, openSUSE Leap, Ansible, Bash, <code>systemd</code>, UFW, fail2ban, Nginx, Docker, Docker Sandboxes (<code>sbx</code> / KVM), rootless Podman, AWS EC2 &amp; DocumentDB.<br />
    <strong>Kestra &amp; Testing:</strong> Java 25, Micronaut, jOOQ, Gradle, JUnit 5, AssertJ, Vue 3, TypeScript, Vite, Pinia, Vitest, Playwright, H2, PostgreSQL, MySQL.<br />
    <strong>Local AI &amp; Systems:</strong> Python, Go, Rust, Node.js/Express, MongoDB, <code>llama.cpp</code>, GGUF quantization.
  </p>
</details>
