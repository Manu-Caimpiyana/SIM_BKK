# Workflow Tim SIM BKK

Panduan kerja bareng di repo ini: branch, commit, push, pull request, dan aturan buat AI.
Baca sekali sebelum mulai ngoding.

## 1. Struktur branch

```
master                ← versi stabil / siap demo. Hanya PM yang merge.
  ├── dev             ← gabungan kerjaan tim dev. Masuk hanya lewat PR.
  │     ├── dev_manu
  │     ├── dev_nara
  │     └── dev_khanapi
  └── UI/UX           ← gabungan kerjaan tim UI/UX. Masuk hanya lewat PR.
        ├── uix_aji
        └── uix_gerald
```

`dev` dan `UI/UX` setara: keduanya hanya bisa PR ke `master`.
`dev_<nama>` dan `uix_<nama>` setara: masing-masing hanya bisa PR ke induknya sendiri.

Jadi tujuan PR tergantung branch kamu:

| Branch kamu | PR ke | Lalu |
|---|---|---|
| `dev_<nama>` | `dev` saja | PM: `dev` → `master` |
| `uix_<nama>` | `UI/UX` saja | PM: `UI/UX` → `master` |

PR yang salah tujuan (misal `uix_aji` → `dev`, atau `dev_nara` → `master`) otomatis ditolak CI.

| Branch | Isinya | Siapa yang boleh merge |
|---|---|---|
| `master` | Kode yang sudah dites dan siap demo | **Hanya PM**, lewat PR dari `dev` atau `UI/UX` |
| `dev` | Integrasi kerjaan tim dev | Lewat PR dari `dev_<nama>`, minimal 1 review |
| `UI/UX` | Integrasi kerjaan tim UI/UX | Lewat PR dari `uix_<nama>`, minimal 1 review |
| `dev_<nama>` / `uix_<nama>` | Kerjaan masing-masing | Pemilik branch |

Aturan:
- **Kerja hanya di branch kamu sendiri.** Jangan commit di branch orang lain.
- Kalau ngerjain fitur besar, boleh bikin sub-branch: `dev_manu/login`, `uix_aji/navbar`.

## 2. Setup pertama kali

```powershell
git clone https://github.com/Manu-Caimpiyana/SIM_BKK.git
cd SIM_BKK
bun install
git switch dev_namakamu
bun dev
```

## 3. Alur kerja harian

**a. WAJIB pull dulu setiap mulai ngoding**
```powershell
git switch dev_namakamu
git pull origin master
git pull origin dev_namakamu
git pull origin dev        # tim uix: git pull origin UI/UX
```
Baris 2 ambil update branch kamu sendiri, baris 3 ambil kerjaan teman dari branch induk kamu
(`dev` untuk `dev_<nama>`, `UI/UX` untuk `uix_<nama>`).
**Jangan mulai ngoding sebelum dua perintah ini jalan.** Makin sering pull, makin kecil konfliknya.

**b. Ngoding, lalu commit kecil-kecil**
```powershell
git status
git add app/login/page.tsx
git commit -m "feat(login): tambah form login"
```
Hindari `git add .` kalau belum cek `git status`; jangan sampai `.env` atau file sampah ikut.

**c. Cek sebelum push**
```powershell
bun run lint
bun run build
```
Kalau error, benerin dulu. Jangan push kode yang bikin build gagal.

**d. Push ke branch sendiri**
```powershell
git push origin dev_namakamu
```

**e. Bikin Pull Request ke branch induk**
Di GitHub: *Compare & pull request* →
- `dev_<nama>`: base `dev`, compare `dev_namakamu`.
- `uix_<nama>`: base `UI/UX`, compare `uix_namakamu`.
Isi template PR, minta review ke 1 teman, tunggu CI hijau, baru merge.

**f. Rilis ke `master`: tugas PM saja**
PR `dev` → `master` dan `UI/UX` → `master` hanya dibuat dan di-merge oleh PM, setelah fiturnya dites. Anggota tim tidak pernah bikin PR ke `master`.

## 4. Format pesan commit

Pakai [Conventional Commits](https://www.conventionalcommits.org/):

```
<tipe>(<bagian>): <apa yang berubah>
```

| Tipe | Kapan |
|---|---|
| `feat` | Fitur baru |
| `fix` | Benerin bug |
| `style` | Ubah tampilan/CSS, tanpa ubah logika |
| `refactor` | Rapihin kode, perilaku sama |
| `docs` | Dokumentasi |
| `chore` | Config, dependency, hal kecil lain |

Contoh: `feat(lowongan): halaman daftar lowongan`, `fix(navbar): menu mobile tidak menutup`.

## 5. Kalau konflik

```powershell
git fetch origin
git merge origin/dev
```
1. Buka file yang konflik (tanda `<<<<<<<`, `=======`, `>>>>>>>`).
2. Pilih/gabungkan isinya, hapus tandanya.
3. `git add <file>` lalu `git commit`.
4. Kalau konfliknya di file punya orang lain, **tanya orangnya dulu**.

## 6. Larangan

- ❌ Push langsung ke `master`, `dev`, atau `UI/UX`.
- ❌ `git push --force` ke branch yang dipakai bareng (`dev`, `UI/UX`, `master`).
- ❌ Commit file rahasia: `.env`, API key, password database.
- ❌ Commit `node_modules/` atau `.next/` (sudah di `.gitignore`).
- ❌ Merge PR sendiri tanpa review.
- ❌ Bikin PR ke `master` (itu tugas PM).
- ❌ Install package baru tanpa bilang ke tim (pakai `bun add`, jangan npm/yarn, biar `bun.lock` konsisten).

## 7. Aturan pakai AI (Claude, Copilot, ChatGPT, dll)

AI boleh dipakai, tapi **kamu yang bertanggung jawab** atas kode yang di-push.

1. AI hanya kerja di branch kamu sendiri (`dev_<nama>` / `uix_<nama>`), tidak pernah di `dev`, `UI/UX`, atau `master`.
2. Baca dan pahami diff sebelum commit. Kalau nggak ngerti kodenya, jangan push.
3. AI wajib jalankan `bun run lint` dan `bun run build` sebelum push.
4. Commit dari AI tetap pakai format Conventional Commits, dan tambahkan baris penanda:
   ```
   Co-Authored-By: Claude <noreply@anthropic.com>
   ```
5. AI **tidak boleh**: force push, merge PR, menghapus branch, mengubah `.github/`, atau commit file rahasia.
6. PR yang sebagian besar dibuat AI: centang kotak "Dibantu AI" di template PR.

Aturan versi lengkap untuk agen AI ada di [AGENTS.md](AGENTS.md).

## 8. Checklist sebelum minta review

- [ ] Sudah `git pull origin dev` (tim uix: `UI/UX`) sebelum mulai ngoding dan sebelum push
- [ ] `bun run lint` lolos
- [ ] `bun run build` lolos
- [ ] Sudah dicoba di browser
- [ ] Tidak ada file rahasia / file sampah
- [ ] Pesan commit sesuai format
