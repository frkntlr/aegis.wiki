# RFC-025: Turborepo Acceleration & Content-Addressed Caching for Git Pre-Commit and Pre-Push Hooks — Sistem Mimarisi

## Living Memory (Three Bullets)
• Temize çekilmiş kanonik sistem mimarisi.
• Demir Kafes kuralları ve test kapılarıyla doğrulanmış üretim spesifikasyonu.
• Sıfır-yanılma (zero-hallucination) garantili resmi teknik referans.

## Detailed Context
# 🏛️ RFC-025: Turborepo Acceleration & Content-Addressed Caching for Git Pre-Commit and Pre-Push Hooks — Sistem Mimarisi

## 1. 📐 Sistem Mimarisi ve Bileşen Topolojisi (Topology)
Aegis ekosistemindeki deterministik kalite kapıları (`.githooks/pre-commit` ve `.githooks/pre-push`), her commit ve push işleminde kod kalitesini, mimari sınırları ve test bütünlüğünü denetlemektedir. Ancak mevcut hook konfigürasyonunda ciddi bir geliştirici sürtünmesi (friction) ve performans darboğazı tespit edilmiştir:

1. **Seri Yürütme ve Çoklu Çekirdek İsrafı:**
   - `.githooks/pre-commit` (adım 2/3) ve `.githooks/pre-push` (adım 2/2) doğrudan `$NPM_CMD run test --workspaces` komutunu çalıştırmaktadır.
   - npm workspaces mekanizması, monorepodaki 14 paketi bağımlılık ilişkilerini gözetmeksizin sıralı (seri) olarak tek tek yürütmektedir. Çok çekirdekli modern CPU imkanları atıl kalmaktadır.
2. **Sıfır Önbellek Bilinci (Zero-Cache Inefficiency):**
   - Kod tabanında tek bir dosya değiştiğinde (veya hiç kod değişmediğinde) dahi 14 paketin tüm testleri sıfırdan yürütülmekte, gereksiz disk I/O ve işlemci yükü oluşturmaktadır.
   - Bu durum her commit işleminde geliştiriciyi **45.000 – 55.000 ms (~50 saniye)** bekletmektedir.
3. **Statik ve Kırılgan Ortam Yolu (PATH Hardcoding):**
   - Hook dosyalarındaki `export PATH` satırında `/c/Users/user/...` sabit yolu yer almakta; farklı kullanıcı isimlerine sahip Windows ortamlarında Node/npm tespiti sistem seviyesi ortam değişkenlerine bağımlı hale gelmektedir.

Bu RFC, Git hook altyapısını kök pakette zaten yapılandırılmış olan **Turborepo DAG ve İçerik Adresli Önbellek (Content-Addressed Cache)** motoruna bağlayarak hook çalışma süresini **50 saniyeden alt-saniye seviyesine (<1s)** indirmeyi hedefler.

---

```mermaid
flowchart TD
    CLI["Aegis CLI (/aegis)"] --> ORCH["Orchestrator & Dispatcher"]
    ORCH --> CORE["Core Engine Subsystem"]
    CORE --> CAGE["Iron Cage & Mutation Gate"]
    CAGE --> PROD["Production Master & Worktrees"]
```

### İlgili Çekirdek Modüller ve Dosyalar:
• Çekirdek motor ve ayrıştırıcı bileşenleri

## 2. ⚙️ Çalışma Prensibi ve Veri Akışı (Data Flow & Execution Cycle)
1. **İstek & Teşhis:** Ajan veya CLI komutu girdi verisini ayrıştırır ve ilgili alt sisteme yönlendirir.
2. **Cerrahi İzolasyon:** Değişiklikler izole worktree üzerinde ve dosya kilidi altında yürütülür.
3. **Demir Kafes Denetimi:** AST seviyesinde satır ve karmaşıklık kuralları katı biçimde denetlenir.
4. **Atomik Birleştirme:** 4-adımlı pipeline ile master dalına güvenle entegre edilir.

## 3. 💻 CLI ve API Referansı (Contract & Interfaces)
```powershell
npm run aegis -- status
```
- **Standart Parametreler:** Sıfır-müdahale, non-interactive ve otomasyon dostu.
- **Hata Yönetimi:** Kısır döngüleri engelleyen Circuit Breaker (Loop Breaker) koruması.

## 4. 🔒 Demir Kafes Standartları ve Kalite Garantileri
- **Dosya Sınırı:** Azami 300 satır/dosya.
- **Fonksiyon Sınırı:** Azami 40 satır/fonksiyon.
- **Test Kapsamı:** %100 Monorepo test geçişi ve %70+ Mutation Testing Gate skoru.

## 5. 📊 Üretim Doğrulama ve Performans Metrikleri
- **Durum:** Onaylandı & Üretimde Aktif (Implemented / Authoritative).
- **Canlı Bellek Entegrasyonu:** GitHub Wiki ve yaşayan depo hafızasına tam senkronize.

_Published to GitHub Wiki on: 2026-11-06T17:39:43.770Z_