<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:3730A3,100:7C3AED&height=190&section=header&text=Guillaume%20Piron&fontSize=44&fontColor=ffffff&fontAlignY=36&desc=Rust%20%C2%B7%20Python%20%C2%B7%20Local%20AI%20%C2%B7%20Privacy%20%C2%B7%20UI%2FUX&descAlignY=58&descSize=16" alt="Guillaume Piron" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=18&pause=1400&color=7C3AED&center=true&vCenter=true&width=720&lines=Building+ForgeNova+%E2%80%94+a+native+AI+IDE+in+Rust+%2B+Slint;Local-first+AI+agents%2C+MCP%2C+on-device+inference;Privacy+%26+compliance+tooling+(GDPR+%2F+CCPA);Designer+turned+systems+developer" alt="Typing intro" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/guillaume-piron-1a657a3b"><img src="https://img.shields.io/badge/LinkedIn-Guillaume_Piron-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="https://crates.io/users/guillaume-piron-dev"><img src="https://img.shields.io/badge/crates.io-guillaume--piron--dev-E6B14C?style=for-the-badge&logo=rust&logoColor=white" /></a>
  <a href="https://www.deviantart.com/pipayofficial"><img src="https://img.shields.io/badge/Design-DeviantArt-05CC47?style=for-the-badge&logo=deviantart&logoColor=white" /></a>
  <a href="mailto:untelec.pro@gmail.com"><img src="https://img.shields.io/badge/Contact-untelec.pro%40gmail.com-444?style=for-the-badge&logo=gmail&logoColor=white" /></a>
</p>

---

## 👋 About me

I'm a **software developer and designer based in Montpellier, France**, and the founder of **[Untelec](https://github.com/Untelec)**, an independent software studio.

I build **complete products, alone, from the first sketch to the signed installer**: system architecture, Rust core, Python AI tooling, native user interfaces, automated tests, documentation, packaging and licensing. Six years as a freelance web developer and UI/UX designer taught me to think about the person using the software first; the last years in Rust taught me to make that software fast, safe and predictable.

What drives my work:

- 🦀 **Native over heavy** — compiled Rust and native UI instead of browser shells
- 🔒 **Local-first and private by design** — your code and your data stay on your machine
- 🤖 **AI as a tool, not a gimmick** — agents that are inspectable, local and under the user's control
- ⚖️ **Digital rights** — software that helps people and companies respect privacy law, not dodge it

<table>
<tr>
<td valign="top" width="50%">

**🔭 Right now**
- Shipping **ForgeNova** (installers for Windows and Linux, macOS build in progress)
- Building **My Safe Place** (Rust / Axum + TypeScript)
- Maintaining **You Decide**, an open-source Claude Code plugin
- Private R&D on AI safety and scientific simulation

</td>
<td valign="top" width="50%">

**🤝 Open to**
- Rust / Python developer roles — remote or Montpellier area
- Freelance missions: desktop apps, dev tools, AI integration, privacy compliance
- Collaboration on open-source developer tooling

</td>
</tr>
</table>

---

## 🧰 Tech stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=rust,py,ts,js,cs,react,nextjs,flutter,fastapi&perline=9" /><br/>
  <img src="https://skillicons.dev/icons?i=postgres,sqlite,redis,docker,linux,windows,azure,git,githubactions,figma,vscode&perline=11" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Slint-native_UI-2379F4?style=flat-square" />
  <img src="https://img.shields.io/badge/Axum-web_backend-000?style=flat-square&logo=rust" />
  <img src="https://img.shields.io/badge/Tokio-async-000?style=flat-square&logo=rust" />
  <img src="https://img.shields.io/badge/MCP-Model_Context_Protocol-6B46C1?style=flat-square" />
  <img src="https://img.shields.io/badge/Ollama-local_LLMs-111?style=flat-square" />
  <img src="https://img.shields.io/badge/LangChain-RAG-1C3C3C?style=flat-square" />
  <img src="https://img.shields.io/badge/CorelDRAW-graphic_design-1BA345?style=flat-square" />
  <img src="https://img.shields.io/badge/FL_Studio-music_production-FF7F00?style=flat-square" />
</p>

<details>
<summary><b>Detailed toolbox</b></summary>

| Domain | What I use |
|---|---|
| **Systems & desktop** | Rust (Tokio, Serde, Clap, Reqwest), Slint, cross-compilation, Windows / macOS / Linux packaging |
| **AI engineering** | Multi-agent orchestration in Python, MCP servers, local inference with Ollama, RAG, prompt engineering, Anthropic & OpenAI APIs |
| **Web** | React, Next.js, TypeScript, Vite, FastAPI, Flask, Axum, REST, GraphQL |
| **Mobile** | Flutter (iOS / Android) |
| **Data** | PostgreSQL, SQLite, Redis, MongoDB |
| **Infrastructure** | Linux & Windows Server administration, virtualisation, network security, Docker, GitHub Actions CI/CD, Azure |
| **Security & privacy** | GDPR / CCPA compliance, RFC 6265 cookie analysis, secrets hygiene, signed commits, zero-trust workstation hardening |
| **Design** | UI/UX, design systems, Figma, CorelDRAW, visual identity, responsive web |
| **Methods** | Clean Architecture, TDD, Agile / Scrum, exhaustive technical documentation |

<!-- TODO : si tu utilises encore des outils de l'ancien README (Kubernetes, Terraform, Ansible, Jenkins, GitLab CI, AWS, GCP, Cisco, Prometheus, Grafana, ELK), ajoute-les à la ligne Infrastructure. -->

</details>

---

## 🚀 Flagship — ForgeNova

> **A native, AI-assisted IDE written in Rust and Slint.** No Electron, no WebView, no Monaco: the editor, the UI and the agent runtime are compiled to native code, and AI runs locally.

<!-- TODO (au lancement) : capture d'écran ou GIF de 10 s de l'IDE, ex.
<p align="center"><img src="assets/forgenova_demo.gif" width="850" alt="ForgeNova in action" /></p>
-->

<table>
<tr>
<td align="center"><b>940+</b><br/><sub>Rust source files</sub></td>
<td align="center"><b>120+</b><br/><sub>Python agent modules</sub></td>
<td align="center"><b>72</b><br/><sub>Slint UI files</sub></td>
<td align="center"><b>1,128</b><br/><sub>automated tests passing</sub></td>
<td align="center"><b>5</b><br/><sub>compiled binaries</sub></td>
<td align="center"><b>2</b><br/><sub>platforms shipped (Win · Linux) · macOS in progress</sub></td>
</tr>
</table>

```mermaid
flowchart LR
    U([Developer]) --> UI["Native UI<br/>Slint"]
    UI --> CORE["Rust core<br/>editor · project · git · terminal"]
    CORE <--> MCP["MCP server"]
    CORE <--> GW["REST gateway"]
    MCP <--> AG["Python agent layer<br/>multi-agent orchestration"]
    AG <--> LLM[("Local models<br/>Ollama")]
    AG -.optional.-> API[("Cloud LLM APIs")]
    CORE --> CLI["CLI"]
```

**Design choices**
- **Custom native text editor** in Slint instead of an embedded web editor — zero runtime web dependencies
- **Agents exposed through MCP**, so the same tools are usable from the IDE, the CLI and external clients
- **Local-first inference**: source code never has to leave the machine
- **Zero compiler warnings policy** and a test suite that runs on every build
- Distribution through signed installers and licensed editions (Community / Pro / Enterprise)

<sub>Source code is proprietary and owned by Untelec.</sub>
<!-- TODO : lien vers le repo vitrine public / releases, ex. https://github.com/Untelec/forgenova -->

---

## 🍪 ICookForms — cookie audit & privacy compliance

[![crates.io](https://img.shields.io/crates/v/icookforms.svg?style=flat-square)](https://crates.io/crates/icookforms)
[![docs.rs](https://img.shields.io/docsrs/icookforms?style=flat-square)](https://docs.rs/icookforms)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue?style=flat-square)](https://github.com/guillaume-piron-dev/ICookForms/blob/main/LICENSE)
![Rust](https://img.shields.io/badge/~17.6k_lines-Rust-orange?style=flat-square&logo=rust)

A Rust CLI **and** library to audit the cookies a website sets and check them against security best practices and privacy law.

| Module | What it does |
|---|---|
| `scanner` | HTTP client + multi-page crawler, extracts cookies from headers and pages |
| `parser` | RFC 6265 / 6265bis attribute parsing and validation |
| `analyzer` | Flags missing `Secure` / `HttpOnly` / `SameSite`, session-hijacking and CSRF exposure |
| `compliance` | GDPR, CCPA/CPRA and LGPD checks, consent analysis |
| `forensics` | Timeline reconstruction, iOS `.binarycookies` parsing, Google Analytics cookie decoding, evidence hashing |
| `ml_analyzer` | Isolation-Forest anomaly detection on cookie behaviour |
| `reporter` | HTML, PDF, JSON, CSV and YAML reports |

```bash
cargo install icookforms
icookforms scan --url https://example.com --output cookies.json --format json
icookforms compliance gdpr --input cookies.json
icookforms report --input cookies.json --format html --output report.html
```

```rust
use icookforms::{Scanner, Analyzer};
use icookforms::types::config::ScanConfig;

let result = Scanner::new(ScanConfig::default())?.scan("https://example.com").await?;
let analysis = Analyzer::new().analyze(&result.cookies)?;
println!("{} cookies · {} security issues", result.cookies.len(), analysis.security_issues.len());
```

→ **[Repository](https://github.com/guillaume-piron-dev/ICookForms)** · **[Documentation](https://docs.rs/icookforms)**

---

## 🧭 You Decide — a human-gated development method for Claude Code

[![License](https://img.shields.io/badge/license-Apache--2.0-blue?style=flat-square)](https://github.com/guillaume-piron-dev/you-decide/blob/main/LICENSE)
![Claude Code](https://img.shields.io/badge/Claude_Code-plugin-7C3AED?style=flat-square)

An open-source **Claude Code plugin** that pushes automation as far as it can go while keeping every strategic decision with a human. Claude researches, plans, writes the tests first, implements and gets reviewed by an independent agent; the developer chooses the architecture, the dependencies and anything that cannot be undone.

| Part | What it does |
|---|---|
| **10 skills** | `setup`, `session`, `decide`, `story-to-tests`, `review`, `close-step`, `milestone`, `memory`, `log`, `compliance` |
| **`reviewer` subagent** | Independent review of the diff before each commit |
| **Guard hooks** | Ask for a "yes" before `git push`, history rewrites and destructive commands; block secrets from being printed or written |
| **Three levels** | Light, Standard, Strict: from a prototype to regulated work |

```
/plugin marketplace add guillaume-piron-dev/you-decide
/plugin install you-decide@you-decide
```

Extracted from the method I use to build My Safe Place. It sends nothing: no network call, no telemetry.

→ **[Repository](https://github.com/guillaume-piron-dev/you-decide)**

---

## 🛡️ My Safe Place — digital-rights protection *(in development)*

A platform that helps individuals **exercise their right to be forgotten and their image rights online**: find where personal content appears, document it, and generate the right requests.

- **Backend**: Rust + Axum · **Frontend**: TypeScript SPA (Vite)
- **Interface in every official EU language + English**, switchable by the user
- Built with the legal groundwork done upfront (GDPR, image rights)
- To be released under **Apache-2.0** by Untelec

---

## 🧪 Private R&D

Alongside my products, I run a private research lab exploring AI safety, multimodal pipelines, scientific simulation and secure communication. The code stays private; **demos and technical walkthroughs are available on request.**

| Area | What I explore | Stack |
|---|---|---|
| 🧠 **AI behaviour & safety** | Diagnosing AI systems: behavioural monitoring, detection and isolation of unsafe model outputs, multi-model connectors | Python |
| 🔀 **Multimodal AI pipelines** | Sequential and asynchronous orchestration across text, image and audio | Python, async |
| 🧬 **Scientific simulation** | Structural modelling and interactive 3D visualisation of biomedical scenarios | Python, Next.js, React |
| 🔐 **Secure communication** | Serverless peer-to-peer messaging with end-to-end encryption | Flutter, cryptography |

<!-- TODO : si Kirébos Networks est toujours actif, l'ajouter ici. -->

---

## ✅ How I work

- **Tests first-class** — large automated suites, `clippy` clean, warnings treated as errors
- **Security hygiene** — no secrets in repositories, signed commits, hardened dev workstation, private-by-default for unreleased code
- **Documentation as a deliverable** — architecture docs, compliance checklists, changelogs, bilingual READMEs (FR / EN)
- **Product thinking** — licensing, pricing, packaging, legal protection of IP: I ship software people can actually install and buy

---

## 🗺️ Journey

```text
2017 ──── Freelance web developer & UI/UX designer
          visual identities, responsive websites, CMS, SEO for small businesses
2020 ──── BTS Graphiste Web-Designer (16/20)
2023 ──── Systems & network administration training (YYYOURS)
          Linux, Windows Server, virtualisation, network security
2024 ──── Switch to systems programming: Rust, Python, AI integration
          EPSI Montpellier — software development · Python certification
2025 ──── Founded Untelec · published ICookForms on crates.io
2026 ──── ForgeNova completed — native AI IDE, installers for Windows and Linux
          My Safe Place relaunched
```

---

## 🎨 Beyond code

- **Graphic & UI design** — visual identities, interfaces and illustration → [portfolio](https://www.deviantart.com/pipayofficial)
- **Music production** — a catalogue of ~800 instrumental tracks registered with SACEM, produced in FL Studio, now exploring AI-assisted vocal production
- **Photography**, and a long-standing interest in **AI research, neuroscience and health innovation**

🗣️ French (native) · English (B2/C1) · Spanish (B1)

---

<details>
<summary><b>🇫🇷 Version française</b></summary>

### À propos

Développeur et designer basé à **Montpellier**, fondateur d'**Untelec**, studio logiciel indépendant. Je conçois des produits complets, seul, de la première maquette à l'installeur signé : architecture, cœur en Rust, outillage IA en Python, interfaces natives, tests, documentation, distribution et licences.

### Projets

- **ForgeNova** — IDE natif assisté par IA, en Rust et Slint, sans Electron ni WebView. 940+ fichiers Rust, 1 128 tests automatisés, 5 binaires, installeurs Windows et Linux (macOS en cours), agents IA locaux via MCP et Ollama.
- **ICookForms** — outil Rust (CLI + bibliothèque) d'audit de cookies et de conformité RGPD / CCPA / LGPD, publié sur crates.io.
- **You Decide** — plugin open source pour Claude Code : une méthode de développement qui automatise au maximum en laissant chaque décision stratégique à l'humain (10 skills, agent de relecture indépendant, garde-fous avant les commandes risquées). Apache-2.0.
- **My Safe Place** — plateforme d'aide à l'exercice du droit à l'oubli et du droit à l'image, interface dans toutes les langues officielles de l'UE. En développement.
- **R&D privée** — sécurité et comportement des IA, pipelines IA multimodaux, simulation scientifique, communication chiffrée. Démonstrations sur demande.

### Ouvert à

Postes de développeur Rust / Python (télétravail ou région de Montpellier), missions freelance (applications desktop, outils développeur, intégration IA, conformité vie privée), collaborations open source.

📫 untelec.pro@gmail.com

</details>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/guillaume-piron-dev/guillaume-piron-dev/output/github-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/guillaume-piron-dev/guillaume-piron-dev/output/github-snake.svg" />
    <img alt="Animation : un serpent parcourt mon graphe de contributions GitHub" src="https://raw.githubusercontent.com/guillaume-piron-dev/guillaume-piron-dev/output/github-snake.svg" />
  </picture>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:7C3AED,100:3730A3&height=110&section=footer" />
</p>
