# RFC-027: Web Dashboard Test Performance and Process Spawn Optimization — Sistem Mimarisi

## Living Memory (Three Bullets)
• Temize çekilmiş kanonik sistem mimarisi.
• Demir Kafes kuralları ve test kapılarıyla doğrulanmış üretim spesifikasyonu.
• Sıfır-yanılma (zero-hallucination) garantili resmi teknik referans.

## Detailed Context
# 🏛️ RFC-027: Web Dashboard Test Performance and Process Spawn Optimization — Sistem Mimarisi

## 1. 📐 Sistem Mimarisi ve Bileşen Topolojisi (Topology)
`packages/web-dashboard` test süiti ~20 saniye sürerek tüm monorepo test süresinin %38'ini tek başına tüketmektedir.
Gerçekleştirilen derin teşhiste aşağıdaki kök nedenler tespit edilmiştir:
1. **HTTP Server Lifecycle Churn (Port 0):** `dashboard.test.js` ve `dashboard-server.test.js` içerisinde 14 kez sıfırdan HTTP sunucusu açılıp kapatılmaktadır. Özellikle `dashboard-server.test.ts` içindeki 7 route/CORS testi her biri ayrı sunucu ayağa kaldırmaktadır.
2. **ProjectHub.discoverProjects Ağ Çağrısı Sızıntısı:** `discoverProjects` offline modunu veya test ortamını kontrol etmeden her `new DashboardServer()` çağrısında arka planda GitHub GraphQL API'sine istek atmaktadır (~3.054 ms/istek).
3. **Windows tasklist Süreç Yükü:** `IdeLauncher.detectRunningIdes()` her `getStatusPayload()` çağrısında `tasklist /FO CSV /NH` çalıştırmaktadır (~353 ms/çağrı).
4. **Tekrarlanan git worktree list Çağrıları:** `WorktreeManager.listWorktrees()` çağrısı `getStatusPayload()` ve `SessionDetector.detectSessions()` tarafından milisaniyeler arayla iki kez ardışık tetiklenmektedir (~120 ms * 2).
5. **RealtimeMetricsService Monorepo Dosya Taraması:** Her snapshot çağrısında 491 dosya diskten taranmakta ve ilk çağrıda 367 dosya AST/Kafes analizine tabi tutulmaktadır.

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

_Published to GitHub Wiki on: 2026-11-06T16:01:01.625Z_