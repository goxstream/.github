<div align="center">

# GoxStream Organization

**Ekosistem Platform Streaming Anime Open-Source Berkinerja Tinggi & Edge Native**

[![Organization](https://img.shields.io/badge/Organization-GoxStream-000000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/goxstream)
[![Primary Runtime](https://img.shields.io/badge/Edge_Runtime-Cloudflare_Workers-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)](https://workers.cloudflare.com/)
[![Core Stack](https://img.shields.io/badge/Framework-Next.js_16-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

</div>

---

> [!NOTE]
> Selamat datang di halaman resmi Organisasi GitHub **GoxStream**. Organisasi ini didedikasikan untuk membangun, memelihara, dan mengoptimalkan platform streaming media modern dengan arsitektur *Edge-First*, portabilitas runtime tinggi, serta pemrosesan data tanpa latensi.

---

## Visi & Arsitektur Ekosistem

GoxStream mengedepankan prinsip transparansi open-source, pemisahan infrastruktur yang bersih (*Infrastructure Isolation*), dan optimasi performa *Web Vitals*.

```mermaid
flowchart TD
    subgraph Organization ["GoxStream GitHub Organization"]
        MetaRepo[".github (Organization Profile & Governance)"]
        MainRepo["goxstream (Core Anime Streaming Engine)"]
    end

    subgraph CoreStack ["Core Technology Stack"]
        NextEngine["Next.js 16 App Router (RSC & CSR)"]
        EdgeWorker["Cloudflare Workers (OpenNext Bundle)"]
        DBEngine["Drizzle ORM (Cloudflare D1 & PostgreSQL)"]
        PlayerEngine["Vidstack Player (HLS / DASH Streaming)"]
    end

    MainRepo --> NextEngine
    NextEngine --> EdgeWorker
    EdgeWorker --> DBEngine
    MainRepo --> PlayerEngine
```

---

## Repositori Utama Organisasi

Berikut adalah daftar repositori publik di bawah organisasi GoxStream:

| Nama Repositori | Deskripsi Utama | Bahasa / Stack | Lisensi |
| :--- | :--- | :--- | :--- |
| **[goxstream](https://github.com/goxstream/goxstream)** | Core Engine Platform Streaming Anime berbasis Next.js 16, Cloudflare Workers, dan Drizzle ORM | TypeScript, React, Tailwind CSS | MIT |
| **[.github](https://github.com/goxstream/.github)** | Berkas profil organisasi, pedoman tata kelola, kebijakan keamanan, dan templat komunitas | Markdown, YAML | MIT |

---

## Standar Tata Kelola & Komunitas

Seluruh repositori dalam organisasi GoxStream mematuhi standar bersama berikut:

1. **Bebas Emoji pada Sumber Kode & Dokumentasi Teknis**: Menjaga kejelasan teks, kompatibilitas terminal, dan profesionalisme dokumentasi.
2. **TypeScript Strict Mode**: Kepatuhan penuh pada keamanan tipe *compile-time* tanpa penggunaan `any` sembarangan.
3. **Pengujian Terotomatisasi**: Setiap Pull Request wajib lolos pengujian unit (Vitest) dan E2E (Playwright).
4. **Keamanan & Vulnerability Disclosure**: Kebijakan pelaporan celah keamanan terpusat diatur melalui berkas `SECURITY.md`.

---

## Tautan Resmi & Resource

- **Repositori Utama**: [goxstream/goxstream](https://github.com/goxstream/goxstream)
- **Pedoman Kontribusi**: [CONTRIBUTING.md](https://github.com/goxstream/.github/blob/main/CONTRIBUTING.md)
- **Kebijakan Keamanan**: [SECURITY.md](https://github.com/goxstream/.github/blob/main/SECURITY.md)
- **Kode Etik**: [CODE_OF_CONDUCT.md](https://github.com/goxstream/.github/blob/main/CODE_OF_CONDUCT.md)
