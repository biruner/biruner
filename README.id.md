# Biruner

Biruner by Bynify Labs

[![Status](https://img.shields.io/badge/status-fase%20desain-orange)](#status-proyek)
[![License](https://img.shields.io/badge/license-AGPL--3.0-blue)](#lisensi)
[![English](https://img.shields.io/badge/readme-English-blue)](README.md)
[![Bahasa Indonesia](https://img.shields.io/badge/baca-Bahasa%20Indonesia-red)](README.id.md)

Biruner adalah control plane open-source by Bynify Labs untuk menjalankan coding agent dari task source eksternal. Source pertama adalah Notion, tapi arsitekturnya dirancang source-agnostic.

Pakai task system yang sudah dipakai untuk planning. Pakai Biruner untuk orchestration: agent profile, rules, permissions, skills, runners, logs, retry, dan status update.

```text
Task Source
(Notion dulu, source lain menyusul)
  -> Biruner Control Plane
  -> Job Queue
  -> Host Runner
  -> Local AI CLI Agent
  -> Git Repo / PR / Artifacts
  -> Biruner Control Plane
  -> Source Status Update
```

## Kenapa Biruner

Banyak coding-agent platform meminta task tinggal di produk mereka. Biruner memilih arah berbeda:

- Task tetap di tools yang sudah dipakai, mulai dari Notion.
- Agent, rules, skills, permissions, integrations, repos, dan runners dikelola dari dashboard.
- Runner dipasang langsung di host dan otomatis mendeteksi AI CLI yang tersedia.
- Agent profile memilih CLI dan model dari hasil discovery runner.
- Runner konek outbound ke control plane.
- Self-hosted jadi prioritas awal, dengan jalan menuju SaaS dan hosted runner di masa depan.

## Konsep Utama

### Control Plane

Dashboard dan API. Mengelola konfigurasi, source integration, agent profile, rules, skills, permissions, runner inventory, scheduling, logs, dan run history.

### Worker

Background process untuk source sync, job scheduling, timeout, lease recovery, dan update status ke source.

### Host Runner

Daemon atau binary yang dipasang langsung di host. Runner konek ke control plane, otomatis mendeteksi AI CLI yang terpasang, mengambil job, menjalankan runtime agent yang dipilih, streaming log, dan mengirim hasil.

Runner tidak memilih tool secara manual. Runner scan host dan melaporkan tool yang tersedia.

### Agent Profile

Profile eksekusi reusable yang dikelola di control panel. Profile memilih AI CLI dan model yang sudah ditemukan runner, lalu mendefinisikan instruction, rules, permissions, skills, timeout, repo behavior, dan result handling.

### Source Adapter

Connector untuk task system eksternal. Notion pertama. GitHub Issues, Linear, Jira, dan GitLab Issues direncanakan berikutnya.

## Fitur Yang Direncanakan

- Source-agnostic task ingestion.
- Notion polling dan field mapping.
- Agent profile dikelola dari dashboard.
- Host-installed runner daemon.
- Automatic AI CLI discovery di runner.
- Model inventory reporting jika didukung CLI.
- Rules, permissions, dan skill packs.
- Postgres-backed job queue dan leases.
- Run timeline, logs, artifacts, retries, dan failure reasons.
- Source status/result sync.
- Docker Compose deployment untuk control plane.
- Mode SaaS di masa depan dengan self-hosted dan hosted runners.

## Contoh Flow

1. Buat task di Notion.
2. Set field seperti `Status = Ready`, `Agent = Codex Backend`, dan `Repo = api-service`.
3. Biruner import task dan membuat job.
4. Host runner yang punya CLI/model yang dibutuhkan mengambil job.
5. Runner menjalankan agent profile yang dikonfigurasi.
6. Biruner mencatat logs, events, changed files, test result, dan artifacts.
7. Biruner update source task dengan run URL, status, PR URL, summary, atau error.

## Status Proyek

Biruner masih berada di fase konsep dan desain arsitektur. Runtime production belum diimplementasikan.

Fokus saat ini:

- product specification
- architecture docs
- contributor docs
- MVP implementation plan

## Scope MVP

Biruner v0.1 harus membuktikan loop penuh dengan Notion sebagai source adapter pertama:

- Docker Compose deployment untuk control plane, worker, dan Postgres.
- Host-installed runner daemon atau binary.
- Runner registration tokens.
- Runner heartbeat dan automatic AI CLI discovery.
- Dashboard untuk tasks, runs, agents, skills, rules, runners, repos, dan integrations.
- Notion polling dengan field mapping yang bisa dikonfigurasi.
- Postgres-backed job queue.
- Generic CLI adapter dan minimal satu first-class AI CLI adapter.
- Run logs dan event timeline.
- Source status/result updates untuk Notion.
- Single-admin atau local-first authentication.

Di luar scope v0.1:

- full multi-tenant SaaS
- billing
- hosted runner marketplace
- Kubernetes orchestration
- complex policy DSL
- internal task board yang menggantikan external task sources

## Dokumentasi

Produk dan arsitektur:

- [Concept](docs/concept.md)
- [Architecture](docs/architecture.md)
- [Control Panel](docs/control-panel.md)
- [Source Adapters](docs/source-adapters.md)
- [Notion Integration](docs/notion-integration.md)
- [Runners](docs/runners.md)
- [Agents, Rules, and Skills](docs/agents-rules-skills.md)
- [Job Lifecycle](docs/job-lifecycle.md)
- [Deployment](docs/deployment.md)
- [Data Model](docs/data-model.md)
- [SaaS and Runner Model](docs/saas-runner-model.md)
- [Roadmap](docs/roadmap.md)

Contributor docs:

- [Contributing Guide](CONTRIBUTING.md)
- [Development Guide](docs/development.md)
- [Project Structure](docs/project-structure.md)
- [Decision Records](docs/decisions.md)
- [Security Policy](SECURITY.md)
- [Code of Conduct](CODE_OF_CONDUCT.md)

Bahasa:

- [English](README.md)
- [Bahasa Indonesia](README.id.md)

## Kontribusi

Biruner masih awal. Kontribusi paling berguna saat ini: feedback desain, proposal source adapter, riset runner detection, security review, dan perencanaan implementasi MVP.

Mulai dari [CONTRIBUTING.md](CONTRIBUTING.md).

Area kontribusi awal yang bagus:

- dokumentasi perilaku AI CLI detection
- proposal source adapter
- contoh skill pack
- contoh Notion mapping
- review security boundary runner
- perbaikan dokumentasi Bahasa Indonesia
- architecture decision records

Contributor guides:

- [Source Adapter Guide](docs/contributor/source-adapter.md)
- [Agent Adapter Guide](docs/contributor/agent-adapter.md)
- [Runner Detector Guide](docs/contributor/runner-detector.md)
- [Skill Pack Guide](docs/contributor/skill-pack.md)
- [Community Guide](docs/community.md)

## Security

Biruner menjalankan command agent di runner machine yang trusted. Perlakukan runner host sebagai execution environment yang sensitif. Lihat [SECURITY.md](SECURITY.md) untuk security model dan proses reporting saat ini.

## Lisensi

Biruner Community Edition direncanakan memakai AGPL-3.0.

Fitur Enterprise dan hosted cloud dapat ditawarkan terpisah oleh Bynify Labs dengan commercial license. SDK dan protocol libraries bisa memakai Apache-2.0 jika license yang lebih permisif lebih cocok untuk ekosistem.
