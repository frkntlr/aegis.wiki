# Google NotebookLM Derin Araştırma & Yaşayan Zemin Gerçeği

## Living Memory (Three Bullets)
• Doğrulanmış zemin kaynakları ([cite: x, y]) ile halüsinasyonsuz mimari sentez ve 3 katmanlı Unified Knowledge Oracle.
• Sıfır-Tıklama Ortam Hasatçısı (CDP port 9222-9229, Chromium DPAPI & Firefox SQLite) ve Konuşma Odaklı Hesap Değiştirme (aegis nlm:switch).
• Tri-State Etkileşimli Yetkilendirme Protokolü (ask_question modalı) ile sıfır sessiz düşüş ve geliştirici rızası.

## 🔬 Google NotebookLM Entegrasyonu & Zemin Gerçeği

Aegis, karmaşık mimari kararlar ve kütüphane seçimlerinde LLM'lerin ezbere ve sıklıkla yanıltıcı cevaplar vermesini engellemek için **Google NotebookLM**'i birincil araştırma motoru olarak kullanır.

```
┌────────────────────────────────────────────────────────┐
│ Unified Knowledge Oracle                               │
├────────────────────────────────────────────────────────┤
│ Tier 1: Google NotebookLM (Zemin Gerçeği & Alıntılar)  │
│    ▲                                                   │
│    ├── Sıfır-Tıklama Ortam Hasatçısı (CDP & DPAPI Vault)│
│    ├── aegis nlm:switch (Konuşma Odaklı Hesap Değişimi) │
│    └── Tri-State Interactive Auth (ask_question Modalı)│
├────────────────────────────────────────────────────────┤
│ Tier 2: Context7 Ground Truth Library Documentation    │
├────────────────────────────────────────────────────────┤
│ Tier 3: Local AST Codebase Memory (Offline Fallback)   │
└────────────────────────────────────────────────────────┘
```

---

### 1. Zemin Gerçeği ve Kaynak Alıntıları (`[cite: x, y]`)
Geleneksel LLM yanıtları kaynak belirtmezken, NotebookLM modelin ürettiği her mimari tespiti gerçek belgelere ve web kaynaklarına bağlar (`[cite: 1, 3, 12]`).
- Ajanlar belirsiz bir API veya protokol hakkında karar verirken kanıtlanmış kaynaklara dayanır.
- Mimari kararlar "varsayım" olmaktan çıkar, doğrulanabilir teknik kararlara (ADR) dönüşür.

---

### 2. Sıfır-Tıklama Ortam Oturum Hasatçısı (Ambient Harvester)
Geliştiricinin sürekli manuel çerez yapıştırmasını engellemek için 3 kademeli otonom oturum keşfi çalışır:
1. **CDP Debug Port Taraması (9222 - 9229):** Açık olan Chromium tarayıcılarındaki Google sekmelerini <100ms içinde tespit eder.
2. **Chromium DPAPI Çerez Kasası:** Chrome, Edge, Brave, Opera ve Vivaldi profil veritabanlarını Windows DPAPI / Master Key ile çözerek oturum jetonlarını ayıklar.
3. **Firefox SQLite Kasası:** Firefox profil dizinindeki `cookies.sqlite` dosyasından Google çerezlerini toplar.

---

### 3. Konuşma Odaklı Hesap Değiştirme (`aegis nlm:switch`)
Kullanıcı sohbette hesap değiştirmek istediğini belirttiğinde:
- Mevcut oturum `.notebooklm-mcp/auth.backup-<timestamp>.json` içine güvenle yedeklenir.
- Sistem sıfır-tıklama ortam tarayıcılarıyla diğer hesapları arar veya `--browser` ile yeni oturum akışını başlatır.

---

### 4. Tri-State Etkileşimli Yetkilendirme Protokolü
Oturum düştüğünde veya bağlantı koptuğunda motor **asla sessizce offline moda düşmez**:
- Antigravity IDE `ask_question` interaktif modalı devreye girer:
  1. `"(Recommended) NotebookLM'e tekrar giriş yap / oturumu yenile"` -> Oturum yenilenir ve işlem devam eder.
  2. `"NotebookLM olmadan (Yerel AST ve Context7 ile) devam et"` -> Yerel zemin gerçeği ile devam edilir.
  3. `"Görevi iptal et"` -> Güvenli biçimde kilitler açılarak durdurulur.

---

### 5. NotebookLM CLI Komutları

| Komut | Açıklama |
|---|---|
| `npm run aegis -- nlm:query "<soru>"` | Doğrulanmış zemin alıntılarıyla NotebookLM'e soru sorar. |
| `npm run aegis -- nlm:research "<konu>" [fast|deep]` | Otonom araştırma başlatır ve sonucu Wiki'ye aktarır. |
| `npm run aegis -- nlm:auth [args]` | Oturumu denetler, tarayıcı veya token modunda yeniler. |
| `npm run aegis -- nlm:switch` | Aktif Google hesabını yedekleyip sıfır-tıklama veya tarayıcı ile değiştirir. |
| `npm run aegis -- nlm:sync` | Proje mimarisini ve yaşayan belleği NotebookLM ile eşitler. |

---
_Published to Aegis Living Memory on: 2026-10-27T03:55:00.000Z_
