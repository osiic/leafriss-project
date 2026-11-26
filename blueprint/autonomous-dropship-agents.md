# Blueprint Arsitektur Autonomous AI Agents Dropshipping

Dokumen ini adalah cetak biru teknis bagaimana agen-agen AI otonom di masa depan (Web Agent, Chatbot Closing Agent, Meta Ads Agent, Content Scheduler Agent) dapat memanfaatkan folder `brands/`, `profile/`, `guideline/`, `materials/`, dan `posts/` di **Leafriss Project**.

---

## 1. Topologi Sistem Multi-Agent

```mermaid
graph TD
    Data[materials/ & anekadropship data] --> Brain[Brand Memory: profile/ & guideline/]
    
    Brain --> AgentContent[Agent 1: Content & Creative Generator]
    Brain --> AgentAds[Agent 2: Meta Ads Specialist]
    Brain --> AgentChat[Agent 3: Customer Service & Closing Chatbot]
    Brain --> AgentWeb[Agent 4: Web & Landing Page Builder]
    
    AgentContent --> OutPosts[posts/ 01-A s/d 12-L]
    AgentAds --> MetaAPI[Meta Graph API / Ads Manager]
    AgentChat --> WAPlatform[WhatsApp Business API & Shopee Chat]
    AgentWeb --> WebStore[Shopify / Scalev / WooCommerce]
```

---

## 2. Peran Masing-Masing Agen AI

### Agent 1: Content & Creative Generator
- **Sumber Data Input**:
  - `brands/[brand]/profile/brand-profile.md` (Persona & Tone)
  - `brands/[brand]/profile/brand-guideline.md` (Copywriting framework PASO)
  - `brands/[brand]/guideline/colors.json` & `typography.md` (Palet warna & font)
  - `brands/[brand]/[product]/materials/product-data.json` & `product-specs.md`
- **Output Kerja**:
  - Menghasilkan 12+ post terurut (A sampai Z) di `brands/[brand]/[product]/posts/[nama]/`.
  - Membuat `caption.txt` lengkap dengan hook, body, CTA, dan 4 klaster hashtag.
  - Memilih dan merender gambar slide carousel, visual thumbnail, atau script storyboard video.

### Agent 2: Meta Ads Specialist (FB, IG, Threads)
- **Sumber Data Input**:
  - Folder post berkode `ADS` (misal: `03-C-ADS`, `07-G-ADS`, `10-J-ADS`).
  - Target audience, objective, headline, primary text, dan creative asset (mp4 / banner png).
- **Eksekusi Otomatis**:
  - Membaca `post-meta.json` dan `caption.txt` untuk membuat Campaign, AdSet, dan Ad Creative di Meta Ads Manager.
  - Mengatur budget harian, bidding cap, dan optimasi event konversi Pixel (Purchase).

### Agent 3: Customer Support & Closing Chatbot (WhatsApp / Shopee Chat)
- **Sumber Data Input**:
  - `brands/[brand]/[product]/materials/product-specs.md` (Bahan, cara pakai, peringatan)
  - `brands/[brand]/profile/brand-guideline.md` (Do's & Don'ts, gaya bicara ramah)
  - Kebijakan COD & promo bundling dari `product-data.json`.
- **Fungsi**:
  - Menjawab pertanyaan calon pembeli: *"Apakah aman buat septic tank?"*, *"Bisa COD ke daerah saya?"*, *"Berapa lama sampai?"*.
  - Melakukan closing otomatis dan konfirmasi alamat pengiriman.

### Agent 4: Web & Landing Page Builder
- **Sumber Data Input**:
  - `materials/LANDING PAGE/` dan `materials/raw-assets-catalog.md`.
- **Fungsi**:
  - Merender halaman toko online / form pemesanan Scalev secara instan untuk melayani trafik dari iklan berbayar.
