# RFC-009: Deep Logic Defects Remediation & Autonomous Execution Hardening Engine — Sistem Mimarisi

## Living Memory (Three Bullets)
• Temize çekilmiş kanonik sistem mimarisi.
• Demir Kafes kuralları ve test kapılarıyla doğrulanmış üretim spesifikasyonu.
• Sıfır-yanılma (zero-hallucination) garantili resmi teknik referans.

## Detailed Context
# 🏛️ RFC-009: Deep Logic Defects Remediation & Autonomous Execution Hardening Engine — Sistem Mimarisi

## 1. 📐 Sistem Mimarisi ve Bileşen Topolojisi (Topology)
Aegis otonom mimarisinin derinliklerinde çalışan arka plan bileşenlerinde tespit edilen kritik mantık hataları, yarış durumları ve eksik entegrasyonlar çözümlenmiştir:
1. **Orphan Task False-Positive Hijacking:** `OrphanTaskReclaimer`, oturum listesi boş veya aktarılmamışken (`sessions = []`), headless CLI (`aegis auto`) modunda dosya kilidi tutan aktif ajanların görevlerini "ölü" kabul ederek zorla geri alıyordu.
2. **Offline Modda Yetim Görev Atlanması:** `core-commands.ts`, canlı GitHub bağlantısı olmadığında yerel `.aegis/issues.json` görevlerini yetim taramasından geçirmiyordu.
3. **Bağıl TypeScript ve Python Import Kopukluğu:** `CrossReferenceLinker`, `./helper.js` gibi bağıl import yollarını normalize etmediğinden hedef `src/helper.ts` dosya düğümüne bağlayamıyor ve gelen çağrı (caller) zincirini koparıyordu; Python import ve kalıtım çözümlemesi eksikti.
4. **Blast Radius Metot Kirliliği:** `GraphQueryEngine`, `Hero.take_damage` gibi metot çağrılarını nokta içerdiği için dosya sanarak `blastRadiusFiles` listesine ekliyordu.
5. **Dosya Yoluyla Sembol Arama:** `SymbolIndexer`, sembol adı yerine dosya yolu ile arama yapıldığında boş sonuç üretiyordu.
6. **Harici CLI Çökme Riski:** `AstGrepBridge`, ast-grep ikili dosyası bulunamadığında işlenmemiş süreç hatalarına (unhandled exception) açıktı.

---

```mermaid
flowchart TD
    CLI["Aegis CLI (/aegis)"] --> ORCH["Orchestrator & Dispatcher"]
    ORCH --> CORE["Core Engine Subsystem"]
    CORE --> CAGE["Iron Cage & Mutation Gate"]
    CAGE --> PROD["Production Master & Worktrees"]
```

### İlgili Çekirdek Modüller ve Dosyalar:
• `packages/core/watchdog/src/orphan-reclaimer.ts`
• `packages/cli/src/commands/core-commands.ts`
• `packages/core/ast-skeleton/src/cross-reference-linker.ts`
• `packages/core/ast-skeleton/src/graph-query-engine.ts`
• `packages/core/ast-skeleton/src/symbol-indexer.ts`
• `packages/core/ast-skeleton/src/ast-grep-bridge.ts`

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

_Published to GitHub Wiki on: 2026-11-06T16:03:04.232Z_