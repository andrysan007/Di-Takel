# PROGRESS | DiTakel

## Status saat ini

Foundation F0 sudah dibuat; **gate tetap HOLD**. Andry menyetujui kelanjutan scope dealernya pada 2026-12-18, tetapi sign-off F0 lintas tim masih pending. Repository saat ini berada di branch `main` pada `4b983a7b2f72035f1637c3aec5f8b784e600fa4b`; `git ls-remote` dan refs lokal tidak menemukan `develop`. Worktree memiliki `.codebase-memory/` untracked yang tidak disentuh. Tidak ada branch fitur, commit, push, merge, atau SQL yang dibuat/dijalankan.

| Task | Status | Hasil / blocker |
|---|---|---|
| T00 | IMPLEMENTED | Solution .NET 10 dan monorepo `src/`, project backend/frontend terpisah, workflow CI build/test ber-pin SHA. GitHub repo/branch process belum dibuat oleh owner. |
| T01 | IMPLEMENTED / DBA REVIEW PENDING | Contracts DTO, entity/mapping EF Core, canonical state machine, SQL 001–005 dan rollback policy. DBA belum ditunjuk/review; skrip tidak dijalankan. |
| T02 | IMPLEMENTED | Loopback HTTPS/Host guard, BFF key, body/concurrency/OTP outer limits, CSP/headers, antiforgery global MVC, typed client fixed HTTPS. Local certificate trust belum diuji. |
| T03 | CODED / RUNTIME NOT VERIFIED | OTP HMAC/CSPRNG, browser binding, persistent serializable rate events, one-time consume, hashed bearer/session TTL, API role lookup, Web memory vault/logout. Perlu SQL Server, secrets lokal, dan security integration tests. |
| T04 | PARTIAL / TESTS BLOCKED | API fallback deny-by-default, role policies, `ICurrentActor` dealer scope primitive. Negative auth/ownership tests belum dapat dijalankan; business routes sengaja belum didaftarkan (404). |
| T05a | IMPLEMENTED | Login/logout dan role shell; menu bisnis berstatus “Belum tersedia”, tidak ada fake data. |
| T05 | BLOCKED / NOT STARTED | Approval Andry untuk scope dealer tercatat; F0 lintas tim masih HOLD dan branch `develop` yang disetujui tidak tersedia. |
| T06 | BLOCKED / NOT STARTED | Approval Andry untuk scope dealer tercatat; F0 lintas tim masih HOLD dan branch `develop` yang disetujui tidak tersedia. |
| T09 (dealer) | BLOCKED / NOT STARTED | Approval Andry untuk scope dealer tercatat; F0 lintas tim masih HOLD dan branch `develop` yang disetujui tidak tersedia. |
| T11 | BLOCKED / NOT RUN | Scanner khusus Semgrep/CodeQL dan secret scanner Gitleaks tidak tersedia; rules belum tersedia/ditinjau. .NET analyzer build dan SCA dicatat terpisah di `security/06-SAST-PLAN-REPORT.md`. |
| F0 Gate | HOLD | Persetujuan BRD/API/DB, DBA review/isolated DB, OTP/security tests, SAST triage, dan review manusia masih diperlukan. |

## Verifikasi aktual

| UTC | Command | Exit / hasil | Bukti dan batas |
|---|---|---|---|
| 2026-12-18 03:18 UTC | `dotnet build src/DiTakel.sln --configuration Release --no-restore` | 0; 0 warning, 0 error | Build solution lokal; SDK 10.0.101. |
| 2026-12-18 03:18 UTC | `dotnet test src/DiTakel.sln --configuration Release --no-build --no-restore` | 0; 15 passed, 0 failed, 0 skipped | Contract/OpenAPI fixtures, state-machine, dan EF model mapping; bukan integration/security tests SQL. |
| 2026-12-18 03:18 UTC | `dotnet restore src/DiTakel.sln --locked-mode` | 0 | Lock files berhasil digunakan. |
| 2026-12-18 03:18 UTC | `dotnet list src/DiTakel.sln package --vulnerable --include-transitive` | 0; tidak melaporkan vulnerable packages | SCA NuGet saja, bukan SAST/secret scan. |
| 2026-12-18 03:21 UTC | Static hash/DDL review SQL 001, 002, 003, 005 | 0; 4 SHA-256 script hashes cocok, tidak ada `DROP`/`TRUNCATE` | Pemeriksaan berkas saja; sintaks/constraint tetap menunggu DBA/SQL Server. |
| 2026-12-18 03:18 UTC | dedicated SAST/secret scan | NOT RUN | `semgrep`, `codeql`, `gitleaks` tidak tersedia di environment. Jangan tafsirkan sebagai zero findings. |
| 2026-12-18 03:18 UTC | SQL runtime verification / `sqlcmd` | NOT RUN | `sqlcmd` tersedia, tetapi tidak ada DB latihan/izin DBA; tidak ada koneksi atau eksekusi skrip. |

## Catatan sesi 2026-12-18

| UTC | Command / pemeriksaan | Hasil | Batas |
|---|---|---|---|
| 2026-12-18 03:35 UTC | Verifikasi `PROGRESS.md` dan `docs/10-FOUNDATION-GATE.md` | Approval manusia belum tercatat; F0 tetap HOLD | T05, T06, dan T09 dealer tidak dimulai; tidak membuat branch fitur. |
| 2026-12-18 03:35 UTC | `git status --short --branch`; `git branch --all --verbose --no-abbrev` | `main` tracking `origin/main`; hanya `main` dan `origin/main` ada; `.codebase-memory/` untracked | Tidak berpindah branch atau mengubah isi untracked. |
| 2026-12-18 03:35 UTC | `dotnet --info` | SDK 10.0.404 | Pemeriksaan toolchain saja. |
| 2026-12-18 03:35 UTC | `dotnet build src\DiTakel.sln --configuration Release --no-restore` | Exit 0; 0 warning, 0 error | Build baseline; tidak mencakup kode T05/T06/T09. |
| 2026-12-18 03:35 UTC | `dotnet test src\DiTakel.sln --configuration Release --no-build --no-restore` | Exit 0; 15 passed, 0 failed, 0 skipped | Hanya test baseline yang tersedia (`DiTakel.ContractTests`); bukan verifikasi fitur dealer atau integration/security test. |
| 2026-12-18 03:35 UTC | SQL / EF migration | NOT RUN | Tidak ada DDL, seed, migration, atau koneksi DB yang dijalankan. |
| 2026-12-18 03:42 UTC | Persetujuan dari Andry | “lanjut aja saya approve” | Dicatat sebagai persetujuan untuk melanjutkan scope workstream Andry; bukan sign-off reviewer F0 lainnya. |
| 2026-12-18 03:43 UTC | `git ls-remote --heads origin develop`; `git branch --all --verbose --no-abbrev` | Tidak ada ref `develop`; hanya `main` dan `origin/main` | Feature branch sesuai alur docs/08 belum dapat dibuat dari baseline yang diminta. |

## Review dan keputusan yang masih diperlukan

- Business scope/UAT: Nanang; API/FE-BE contract: Andry, Dicky, Farrel; OTP/security: Agung; environment/Git/DB: Surya; SQL: DBA yang ditunjuk — sign-off selain persetujuan scope Andry masih PENDING pada BRD.
- Setelah F0 diterima dan branch `develop` tersedia, Andry melanjutkan T05/T06/T09 dealer; Farrel T08/T09 warehouse.
- Baseline source belum mempunyai commit SHA karena repo Git belum disiapkan. Tidak ada bukti SAST, OTP SQL, certificate, atau authorization integration yang dibuat-buat.
