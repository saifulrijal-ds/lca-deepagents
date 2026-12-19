# Alur git untuk kursus Deep Agents

File ini untuk kamu baca, bukan untuk Claude Code. Taruh di `notes/git-workflow.md`. Diagram Mermaid tampil sebagai gambar di halaman GitHub fork-mu. Aturan lengkapnya ada di bagian "Git workflow" pada `CLAUDE.md`, dan kalau ada beda, `CLAUDE.md` yang berlaku.

## 1. Tiga tempat

```mermaid
flowchart LR
    U["upstream: repo resmi"] -->|"fork, sekali"| O["origin: fork di GitHub"]
    O -->|"clone / pull"| L["lokal: folder di WSL"]
    L -->|"push"| O
    U -->|"fetch upstream, lalu merge"| L
```

## 2. Awal sesi atau modul baru

```mermaid
flowchart TD
    A["git fetch upstream"] --> B{"Ada update resmi untuk modul ini?"}
    B -- ya --> C["Setelah kamu setuju: git merge upstream/main, lalu uv sync"]
    B -- tidak --> D["Kerjakan modul di main, di salinan *_exercise, versi terkunci"]
    C --> D
```

## 3. Setelah modul selesai

```mermaid
flowchart TD
    A["Commit pekerjaan modul di main"] --> B["Push ke origin/main setelah kamu setuju"]
    B --> C{"Cek versi paket terbaru?"}
    C -- tidak --> N["Modul berikutnya"]
    C -- ya --> D["uv tree --outdated --depth 1, lalu baca release notes"]
    D --> E{"Selisih signifikan?"}
    E -- tidak --> F["Catat di notes/drift-log.md di main"]
    E -- ya --> G["Di branch check/modul-latest: uv add versi baru, uji ulang, bandingkan dengan docs, commit di branch itu"]
    G --> G2["git switch main, lalu uv sync, pastikan versi kembali terkunci"]
    G2 --> F
    F --> H["Hapus branch check (dengan persetujuan), atau simpan sebagai latest"]
    H --> N
```

## 4. Kenapa latihan dikerjakan di salinan `_exercise`

Git di repo ini tidak menggabungkan file `.py`, `.md`, dan `.json` per baris. Kalau kamu mengedit file homework asli lalu LangChain juga mengubah file yang sama, seluruh file jadi konflik. Salinan `_exercise` tidak ada di repo resmi, jadi tidak pernah bentrok. Contoh: `m1.5_homework.py` menjadi `m1.5_homework_exercise.py`, dan folder `python/m5/homework/` menjadi `python/m5/homework_exercise/`.

## 5. Pegangan singkat

| Situasi | Yang dilakukan |
|---|---|
| Sedang mengerjakan modul | Ikuti versi kursus. Jangan upgrade apa pun di `main`. |
| Repo resmi punya commit baru untuk modul yang akan kamu kerjakan | Merge dari upstream (setelah kamu setuju), lalu `uv sync`. |
| Paket punya versi lebih baru | Cek di branch `check/*`. Hasilnya hanya dicatat di `drift-log.md`. |
| Dokumentasi terbaru beda dari pelajaran | Catat saja. File kursus tidak diedit. |
| Mau menyimpan kode yang disesuaikan ke versi baru | Pakai branch `latest`, tidak pernah digabung ke `main`. |
