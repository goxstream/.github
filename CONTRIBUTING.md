# Pedoman Kontribusi Organisasi GoxStream

Terima kasih atas minat Anda untuk berkontribusi pada proyek **GoxStream**. Dokumen ini memberikan panduan teknis dan alur kerja standar untuk memastikan kontribusi Anda dapat ditinjau dan digabungkan secara efisien.

---

## Prinsip Pengembangan Utama

1. **Inspeksi Sebelum Memodifikasi**: Pelajari arsitektur dan pustaka eksis sebelum membuat modul baru.
2. **Penggunaan Kembali Kode**: Gunakan kembali komponen, kait (*hooks*), dan utilitas yang sudah ada. Tidak diperkenankan membuat duplikasi fungsi.
3. **Bebas Emoji pada Sumber Kode & Dokumentasi**: Komentar kode, pesan commit, dokumentasi markdown, dan log wajib bebas emoji.
4. **TypeScript Strict Mode**: Kepatuhan penuh pada tipe ketat tanpa mengabaikan penanganan kesalahan.
5. **Colocation Fitur**: Komponen khusus fitur tetap berada di dekat rutenya (`src/app/<feature>/components`).

---

## Alur Kerja Git & Penamaan Commit

GoxStream menggunakan alur kerja berbasis fitur dengan format pesan commit konvensional (*Conventional Commits*):

### Format Commit Standard:
```text
<tipe>(<lingkup>): <deskripsi singkat ringkas>
```

### Tipe Commit yang Diterima:
- `feat`: Penambahan fitur baru.
- `fix`: Perbaikan bug atau kesalahan logika.
- `docs`: Perubahan atau penambahan dokumentasi.
- `style`: Perubahan format kode yang tidak mempengaruhi arti kode.
- `refactor`: Perombakan kode tanpa mengubah fitur atau memperbaiki bug.
- `test`: Penambahan atau perbaikan pengujian unit/E2E.
- `chore`: Pemeliharaan build tool, pustaka dependensi, atau konfigurasi.

---

## Alur Pengajuan Pull Request (PR)

```mermaid
flowchart TD
    Fork["1. Fork Repositori & Buat Branch Fitur"] --> Dev["2. Pengembangan & Pengujian Lokal (pnpm dev & pnpm test:unit)"]
    Dev --> LintCheck["3. Verifikasi Strict Mode & Linter (pnpm lint)"]
    LintCheck --> PushBranch["4. Push ke Remote Branch"]
    PushBranch --> OpenPR["5. Buka Pull Request ke Branch canary"]
    OpenPR --> Review["6. Review Kode & CI/CD Pipeline Checks"]
    Review --> Merge["7. Merge ke Branch Utama"]
```

> [!IMPORTANT]
> Pastikan Pull Request Anda telah dilengkapi dengan deskripsi perbaikan, tautan ke Issue terikat, serta hasil pengujian lokal sebelum meminta peninjauan kode.
