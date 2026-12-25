# Nalar Backlog Skills (NBS)
## Product Requirements Document (PRD)

| Field | Value |
|---|---|
| Product | Nalar Backlog Skills |
| Short name | NBS |
| Document | PRD |
| Version | 0.1 |
| Status | Draft for review |
| Date | 25 December 2026 |
| Product owner | User |
| Implementation owner | Coding agent |
| Source of truth | Approved project decisions and this PRD/SRS |

---

## 1. Executive Summary

Nalar Backlog Skills (NBS) adalah kumpulan Agent Skills untuk membantu AI coding agent membaca, membuat, dan memperbarui data project di Backlog.md.

NBS merupakan pengembangan dari NalarPlane Skills (NPS). NBS mengganti Plane.so dan Plane MCP dengan Backlog.md dan Backlog CLI. NBS mempertahankan satu entry point utama, yaitu `nb-master`, serta skill khusus untuk Taste Learning.

NBS bukan aplikasi project management, bukan agent runtime, dan bukan coding agent. NBS adalah lapisan instruksi dan standar agar agent menggunakan Backlog.md secara konsisten.

Versi awal hanya memiliki dua skill:

1. `nb-master`: membaca dan mengelola Tasks, Subtasks, Comments, Docs, dan Decisions.
2. `nb-taste-learning`: mengidentifikasi pola preferensi user, membuat proposal, meminta persetujuan, dan menyimpan Taste.

Skill menggunakan reference dan template internal. Create, read, dan update tidak dibuat sebagai skill terpisah karena merupakan operasi di dalam `nb-master`.

## 2. Problem Statement

AI coding agent dapat memahami konteks percakapan, tetapi hasil pencatatan ke task tracker sering tidak konsisten. Masalah yang ingin diselesaikan:

- Struktur task berbeda antar-agent dan antar-sesi.
- Konteks penting dari percakapan dapat hilang saat dibuat menjadi task.
- Agent dapat membuat task duplikat.
- Task, subtask, komentar, dokumen, dan keputusan dapat tercampur.
- Catatan implementasi dan handoff tidak selalu memiliki format yang jelas.
- Preferensi user dapat berulang kali dijelaskan karena belum disimpan sebagai knowledge yang disetujui.
- Penggunaan CLI yang salah dapat merusak metadata Backlog.

## 3. Product Goals

1. Menyediakan satu pintu masuk untuk seluruh operasi Backlog melalui `nb-master`.
2. Mengubah konteks percakapan menjadi task yang dapat dikerjakan coding agent.
3. Menyediakan format task, subtask, implementation notes, testing notes, handoff, docs, dan decisions yang konsisten.
4. Membaca task beserta subtask, dependency, komentar, dokumen terkait, dan keputusan yang relevan.
5. Menghindari duplikasi dan kehilangan konteks.
6. Menggunakan Backlog CLI sebagai satu-satunya interface untuk operasi data Backlog.
7. Memverifikasi setiap operasi tulis.
8. Mengelola Taste secara terpisah dari keputusan resmi project.
9. Mengikuti pola distribusi Agent Skills seperti NPS.
10. Menjaga skill tetap kecil, mudah dipelihara, dan hemat token.

## 4. Non-goals

NBS tidak akan:

- Menggantikan Backlog.md.
- Membuat database, local index, atau task store sendiri.
- Menggunakan Plane.so atau Plane MCP.
- Menjadi coding agent yang mengimplementasikan source code.
- Menjadi orchestrator multi-agent.
- Menyediakan skill eksplorasi, PRD authoring, SRS authoring, debugging, research, slicing, atau code verification.
- Membuat skill wrapper untuk setiap perintah CLI.
- Menyimpan Taste tanpa persetujuan user.
- Mengubah official Decision secara diam-diam.
- Mengklaim runtime compatibility tanpa pengujian.

Pekerjaan eksplorasi, riset, PRD, dan analisis teknis dapat dilakukan oleh skill atau agent lain. Setelah hasilnya siap, user dapat meminta `nb-master` mencatatnya ke Backlog.

## 5. Target Users

### Primary user
Developer atau product owner yang menggunakan AI coding agent dan Backlog.md untuk mengelola pekerjaan project.

### Target agent runtimes
- OpenCode
- OMP (Oh My Pi)
- Hermes
- Runtime lain yang mendukung Agent Skills

Daftar ini adalah target pengujian. Status supported harus ditentukan berdasarkan hasil pengujian, bukan asumsi format.

## 6. Product Scope

### 6.1 Core skill: `nb-master`

`nb-master` adalah entry point utama dan menangani:

| Capability | Description |
|---|---|
| Create task | Membuat task dari instruksi atau konteks percakapan |
| Update task | Memperbarui judul, deskripsi, prioritas, status, labels, plan, AC, references, dan metadata |
| Search task | Mencari task yang sudah ada sebelum membuat task baru |
| Read task | Membaca detail task dalam format yang mudah dipahami agent |
| Read task context | Membaca parent, subtasks, dependencies, comments, docs, decisions, dan progress |
| Create subtask | Membuat subtask yang terhubung ke parent task |
| Update subtask | Memperbarui subtask melalui operasi task |
| Task comments | Mencatat diskusi, implementation progress, testing, debugging, dan handoff |
| Docs | Membuat, membaca, mencari, dan memperbarui dokumen project |
| Decisions | Membaca, membuat, mengubah status, dan menghubungkan keputusan resmi |
| Verification | Membaca kembali data setelah operasi tulis |
| Handoff | Menulis konteks agar pekerjaan dapat dilanjutkan agent atau sesi lain |

### 6.2 Supporting skill: `nb-taste-learning`

`nb-taste-learning` menangani:

- Identifikasi learning signal.
- Pemeriksaan Taste yang sudah ada.
- Pengelompokan pola.
- Pembuatan proposal Taste.
- Persetujuan atau penolakan user.
- Penyimpanan Taste yang disetujui.
- Pembaruan, pengarsipan, dan pemeriksaan konflik Taste.

### 6.3 Internal references and templates

Reference dan template bukan skill yang dapat dipanggil sendiri.

`nb-master` menggunakan reference untuk aturan operasi dan template untuk menjaga konsistensi hasil.

## 7. User Workflows

### 7.1 Create task from conversation

1. User meminta task dibuat dari konteks percakapan.
2. `nb-master` mengidentifikasi tujuan dan batas pekerjaan.
3. `nb-master` membedakan keputusan final, rekomendasi, asumsi, dan pertanyaan terbuka.
4. `nb-master` mencari task yang mungkin sudah ada.
5. Jika task sudah ada, agent menawarkan atau melakukan update sesuai maksud user.
6. `nb-master` memilih template sesuai ukuran dan risiko pekerjaan.
7. `nb-master` membuat task dengan Backlog CLI.
8. `nb-master` membaca kembali task untuk memastikan isi dan metadata benar.
9. Agent melaporkan ID task dan ringkasan hasil.

### 7.2 Read task

1. User menyebut ID atau deskripsi task.
2. `nb-master` mencari task bila ID tidak tersedia.
3. `nb-master` membaca task detail.
4. Jika relevan, agent membaca subtasks, dependency, comments, linked docs, dan decisions.
5. Agent menyajikan ringkasan, status, pekerjaan tersisa, risiko, dan next steps.
6. Agent tidak mengubah data saat permintaan hanya untuk membaca.

### 7.3 Create subtasks

1. Baca parent task.
2. Identifikasi pekerjaan yang dapat dipisahkan.
3. Pastikan setiap subtask memiliki hasil yang jelas dan dapat diverifikasi.
4. Bedakan parent-child relationship dari dependency.
5. Buat subtask dengan parent ID.
6. Tambahkan dependency hanya jika urutan kerja memang diperlukan.
7. Baca kembali parent dan daftar subtask.

### 7.4 Record implementation or testing

1. Baca task target.
2. Ringkas hasil nyata dari agent pelaksana.
3. Pisahkan progress, implementation notes, testing evidence, issue, dan handoff.
4. Tambahkan catatan sebagai comment atau field yang sesuai.
5. Ubah status hanya jika diminta atau jika workflow dan bukti mendukungnya.
6. Baca kembali task dan verifikasi catatan.

### 7.5 Create or update project docs

1. Tentukan apakah konten adalah dokumen reusable atau catatan task.
2. Gunakan Docs untuk PRD, SRS, technical documentation, dan panduan reusable.
3. Gunakan Task Comments untuk diskusi atau catatan siklus hidup task.
4. Buat atau perbarui dokumen melalui Backlog CLI.
5. Hubungkan dokumen ke task yang relevan.
6. Baca kembali dokumen.

### 7.6 Taste learning

1. Identifikasi sinyal yang mungkin menunjukkan preferensi.
2. Pastikan sinyal bukan sekadar requirement khusus atau bug.
3. Periksa Taste yang sudah ada.
4. Buat proposal atomik dengan bukti dan cakupan.
5. Minta persetujuan user.
6. Simpan hanya setelah disetujui.
7. Periksa konflik dengan Taste lain atau official Decisions.

## 8. Artifact Mapping

| Information | Backlog location |
|---|---|
| Task | Backlog Tasks |
| Subtask | Backlog task dengan parent reference |
| PRD | Backlog Docs |
| SRS | Backlog Docs |
| Technical documentation | Backlog Docs |
| Reusable guide | Backlog Docs |
| Official project decision | Backlog Decisions |
| Task-specific question and answer | Task Q&A |
| Discussion and implementation progress | Task Comments / notes |
| Testing evidence | Task Comments / notes |
| Handoff | Task Comments |
| Taste | `backlog/docs/knowledge/taste/` |

Taste disimpan sebagai dokumen biasa di area Docs. Folder `proposed/` dan `archived/` dapat digunakan sebagai path organisasi. Format ID Taste bukan ID managed document Backlog kecuali CLI mendukung mekanisme tersebut. Implementasi harus menghindari konflik antara ID buatan Taste dan ID dokumen Backlog.

## 9. Task Quality Standard

Setiap task harus memenuhi prinsip berikut:

- Judul menyatakan hasil yang ingin dicapai.
- Deskripsi menjelaskan konteks, masalah, dan tujuan.
- Scope dan non-goals ditulis bila relevan.
- Acceptance Criteria dapat diuji.
- Dependencies hanya ditambahkan jika ada ketergantungan nyata.
- References dan Docs ditautkan bila tersedia.
- Asumsi dan pertanyaan terbuka ditandai.
- Detail teknis tidak boleh dikarang.
- Task cukup lengkap agar agent lain dapat melanjutkan tanpa membaca seluruh percakapan.

Kedalaman template bersifat adaptif:

- Small: title, context, expected result, acceptance criteria.
- Medium: background, problem, objective, scope, implementation notes, acceptance criteria.
- Large: PRD/SRS terpisah, task breakdown, dependencies, risks, test requirements, and links.

## 10. Installation and Distribution

NBS mengikuti pola repository Agent Skills seperti NPS.

Repository yang direncanakan: `mdhb2/nalar-backlog-skills` (nama/owner harus dikonfirmasi saat repository dibuat).

Struktur tingkat atas:

```text
nalar-backlog-skills/
├── nb-master/
│   ├── SKILL.md
│   ├── references/
│   └── templates/
├── nb-taste-learning/
│   ├── SKILL.md
│   ├── references/
│   └── templates/
├── README.md
├── LICENSE
└── AGENTS.md
```

Setiap skill harus dapat dipasang secara terpisah. Instalasi semua skill juga harus tersedia.

Contoh instalasi mengikuti Skills CLI:

```bash
npx skills add mdhb2/nalar-backlog-skills
npx skills add mdhb2/nalar-backlog-skills --skill nb-master
npx skills add mdhb2/nalar-backlog-skills --skill nb-taste-learning
```

Perintah aktual untuk memilih semua skill, update, dan remove harus diperiksa pada versi Skills CLI yang digunakan. README tidak boleh mendokumentasikan opsi yang belum diverifikasi.

## 11. Product Requirements

### PR-01: Single entry point
`nb-master` MUST menjadi entry point untuk operasi Backlog.

### PR-02: Context-aware task creation
`nb-master` MUST menggunakan konteks percakapan yang tersedia dan relevan. Agent MUST membedakan keputusan final, rekomendasi, asumsi, dan open questions.

### PR-03: Duplicate detection
Sebelum membuat task, `nb-master` MUST mencari task yang memiliki tujuan atau scope serupa.

### PR-04: Adaptive template
`nb-master` MUST memilih template task berdasarkan ukuran dan risiko pekerjaan.

### PR-05: Task read
`nb-master` MUST dapat membaca detail task dan mengambil konteks relasi yang relevan.

### PR-06: Subtask support
`nb-master` MUST dapat membuat, membaca, dan memperbarui subtask dengan parent relationship yang benar.

### PR-07: Comments and lifecycle notes
`nb-master` MUST dapat menulis komentar untuk progress, implementation, testing, debugging, dan handoff.

### PR-08: Docs management
`nb-master` MUST dapat membuat, membaca, mencari, dan memperbarui Docs menggunakan Backlog CLI.

### PR-09: Decisions management
`nb-master` MUST dapat membaca dan mengelola Decisions. Keputusan baru harus berstatus proposed sampai disetujui.

### PR-10: CLI-only data operations
Semua operasi data Backlog MUST menggunakan Backlog CLI. Skill MUST NOT mengedit file task, docs, decisions, atau metadata Backlog secara langsung.

### PR-11: Write verification
Setiap operasi tulis MUST diikuti pemeriksaan hasil melalui CLI.

### PR-12: Taste approval
`nb-taste-learning` MUST meminta persetujuan user sebelum mengaktifkan Taste baru atau perubahan material pada Taste.

### PR-13: Taste separation
Taste MUST dipisahkan dari official Decisions dan requirement task.

### PR-14: Skill portability
Skill MUST mengikuti format Agent Skills dan tidak bergantung pada satu model/runtime.

### PR-15: Installation
Repository MUST mendukung instalasi individual dan instalasi seluruh skill melalui Skills CLI setelah diuji.

## 12. Quality Attributes

| Attribute | Requirement |
|---|---|
| Simplicity | Maksimal dua skill utama pada rilis awal |
| Maintainability | Reference dan template dipisah dari SKILL.md |
| Token efficiency | Hanya membaca reference yang relevan |
| Reliability | Read-after-write verification |
| Portability | Tidak menggunakan API runtime khusus |
| Traceability | Task, Docs, Decisions, dan comments saling terhubung |
| Safety | Tidak melakukan destructive operations tanpa persetujuan |
| Consistency | Template dan writing standards digunakan pada semua operasi |
| Human control | User tetap menentukan keputusan dan approval |

## 13. Success Metrics

- Task yang dibuat memiliki struktur sesuai template.
- Tidak ada task duplikat yang dibuat saat task serupa dapat ditemukan.
- Task dapat dibaca beserta subtask dan konteks relasinya.
- Hasil write dapat dibaca kembali dan cocok dengan permintaan.
- PRD/SRS tersimpan sebagai Docs dan terhubung ke task terkait.
- Taste tidak diaktifkan tanpa persetujuan.
- Instalasi per-skill dan instalasi seluruh skill lulus pengujian.
- OpenCode, OMP, dan Hermes hanya dinyatakan kompatibel setelah lulus tes masing-masing.

## 14. Risks and Mitigations

| Risk | Mitigation |
|---|---|
| CLI changes between versions | Pin/test supported Backlog CLI version; inspect `--help` and agent instructions |
| Task duplicates | Search before create; compare intent and scope |
| Context loss | Preserve source context, decisions, assumptions, and open questions |
| Overloaded task | Use adaptive template and subtask breakdown |
| Wrong artifact location | Enforce artifact mapping |
| Direct file edits break metadata | CLI-only rule |
| Taste overgeneralization | Evidence threshold and explicit approval |
| Runtime incompatibility | Test each runtime; publish only verified support |
| Multi-line shell quoting errors | Use safe quoting and CLI-supported multiline methods |

## 15. Delivery Plan

### Phase 0 — CLI capability validation — Done
- Determine supported Backlog CLI version.
- Read `backlog agent-instructions`.
- Validate task, subtask, comments, docs, and decisions commands.
- Record command output and limitations.

### Phase 1 — Skill foundation — Done
- Create repository structure.
- Write skill frontmatter and SKILL.md.
- Add references and templates.
- Add README and installation instructions.

### Phase 2 — `nb-master` — Done
- Implement create/read/update/search workflows.
- Add templates and artifact mapping.
- Add duplicate detection.
- Add write verification.
- Add comments, Docs, and Decisions.

### Phase 3 — `nb-taste-learning` — Done
- Define Taste record format.
- Implement signal evaluation and proposal.
- Implement approval flow.
- Implement storage and conflict checks.

### Phase 4 — Quality and compatibility — Done
- Test install/update/remove.
- Test workflows end-to-end.
- Test OpenCode, OMP, Hermes.
- Review token usage and reference loading.
- Fix documentation.

Evidence: `docs/NBS-Phase4-validation-v0.1.md`. OpenCode 2.6.7 fully tested; OMP 19.8.8 install + discovery only; Hermes not tested (not installed).

## 16. Acceptance Criteria

The product is ready for initial release when:

1. Exactly two core skill directories exist: `nb-master` and `nb-taste-learning`.
2. Both skills have valid `SKILL.md` files and required frontmatter.
3. `nb-master` includes read/write references and task/document templates.
4. All Backlog mutations use CLI commands.
5. Create task, update task, read task, search, subtask, comments, docs, and decisions workflows pass tests.
6. Read-after-write verification is implemented.
7. Taste proposal requires explicit approval.
8. Taste records are stored separately from official Decisions.
9. Individual installation and full installation pass Skills CLI tests.
10. Runtime support claims match actual test results.
11. README documents prerequisites, installation, update, removal, usage, and troubleshooting.

## 17. Open Decisions / Validation Items

Resolved with user approval on 2026-12-25:

- GitHub repository owner and name: `mdhb2/nalar-backlog-skills`.
- Minimum supported Backlog.md CLI version: `2.0.6` (newer versions untested).
- Skills CLI syntax (v1.12.2): `add --all`, `-s <skill>`, `--list`, `list`, `update`, `remove`, `--copy`.
- Taste storage: Backlog Docs under `knowledge/taste/active` (labels `taste,active`) and `knowledge/taste/proposed` (labels `taste,proposed`); ID = Backlog `doc-N`; archive via `backlog doc archive`.
- Task notes convention: `--append-notes` for implementation progress, `--comment` for testing evidence and handoff, `--final-summary` only during finalization.
- Release gate runtime: OpenCode 2.6.7 (full test pass). OMP 19.8.8 is install + discovery only; Hermes is not tested. Full OMP and Hermes tests are skipped for v0.1 and both are documented as unsupported.

## 18. References

### Project sources
- `nbs-handoff.md` — project direction, artifact mapping, Taste model, CLI safety rules.
- `NalarPlane-Skills-Handoff.md` — NPS architecture and installation pattern.
- `LCS-SOT.md` — lifecycle, traceability, verification, and continuity principles.
- `skill-apaini.md` — Agent Skills writing guidance.

### External sources
- Backlog.md CLI reference: https://github.com/MrLesk/Backlog.md/blob/main/CLI-INSTRUCTIONS.md
- Backlog.md agent instructions: https://github.com/MrLesk/Backlog.md/blob/main/AGENTS.md
- Skills CLI: https://www.skills.sh/docs/cli

External CLI examples in this PRD are a baseline from the upstream documentation available on 25 December 2026. The implementation MUST validate them against the installed CLI version.
