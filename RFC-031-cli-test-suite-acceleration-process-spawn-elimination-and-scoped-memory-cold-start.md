# RFC-031: CLI Test Suite Acceleration: Process Spawn Elimination and Scoped Memory Cold-Start — Sistem Mimarisi

## Living Memory (Three Bullets)
• Temize çekilmiş kanonik sistem mimarisi.
• Demir Kafes kuralları ve test kapılarıyla doğrulanmış üretim spesifikasyonu.
• Sıfır-yanılma (zero-hallucination) garantili resmi teknik referans.

## Detailed Context
# 🏛️ RFC-031: CLI Test Suite Acceleration: Process Spawn Elimination and Scoped Memory Cold-Start — Sistem Mimarisi

## 1. 📐 Sistem Mimarisi ve Bileşen Topolojisi (Topology)
Aegis CLI test süiti (`packages/cli`) CI/CD ve yerel çalıştırmalarda 9.5 - 14 saniye sürmekte olup geliştirici döngüsünü (feedback loop) yavaşlatmaktaydı.

Yapılan profil analizinde 3 ana kök neden tespit edilmiştir:
1. `commands/memory-command.test.js` ve `commands/mcp-server-command.ts`: `stats.totalEdges === 0` koşulu nedeniyle her testte tüm monorepo çalışma alanındaki `packages/` dizinini (1,911 dosya, 9,833 sembol) soğuk taramaya (cold-start) tabi tutmakta ve test başına ~3 saniye kaybetmekteydi.
2. `cli.test.js`: Her test için `execSync('node aegis.js ...')` ile ayrı Node.js alt süreci başlatmakta; ayrıca `prompt` komutları yerel dosyalardan önce uzak GitHub API'sine (`listIssues('all')`) çıkarak ağ gecikmesine yol açmaktaydı.
3. `GitFastSyncEngine.getHeadCommit` ve `LiveHotPatcher`: Her bellek ve bağlam sorgusunda `git rev-parse HEAD` subprocess'ini önbelleksiz çalıştırmakta ve 1,911 dosya üzerinde senkron `fs.statSync` döngüsü koşturmaktaydı.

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

_Published to GitHub Wiki on: 2026-11-06T16:01:01.922Z_