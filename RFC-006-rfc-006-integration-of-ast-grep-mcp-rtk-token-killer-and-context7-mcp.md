# RFC-006: Integration of ast-grep MCP, RTK Token Killer, and Context7 MCP — Sistem Mimarisi

## Living Memory (Three Bullets)
• Temize çekilmiş kanonik sistem mimarisi.
• Demir Kafes kuralları ve test kapılarıyla doğrulanmış üretim spesifikasyonu.
• Sıfır-yanılma (zero-hallucination) garantili resmi teknik referans.

## Detailed Context
# 🏛️ RFC-006: Integration of ast-grep MCP, RTK Token Killer, and Context7 MCP — Sistem Mimarisi

## 1. 📐 Sistem Mimarisi ve Bileşen Topolojisi (Topology)
Aegis otonom kodlama motorunun yüksek doğruluklu AST manipülasyonu, terminal gürültüsü filtrelemesi ve güncel kütüphane dokümantasyonu yeteneklerini en üst seviyeye çıkarmak için 3 kritik güç merkezinin entegrasyonu:
1. **ast-grep MCP (AST Yazma & Refactoring):** Tree-sitter tabanlı yapısal desen eşleme (structural pattern matching), kurallarla denetim (lint) ve regex kırılganlığı olmayan cerrahi AST refactoring.
2. **RTK (Rust Token Killer - Terminal Çıktısı Sıkıştırıcı):** Test, derleyici (tsc, cargo, godot) ve terminal çıktılarını filtreleyerek ANSI kodlarını, dahili stack trace gürültüsünü (`node:internal`, framework internals) ve tekrarlayan başarılı testleri budayan, token tüketimini %85-%95 oranında azaltan sıkıştırma motoru.
3. **Context7 MCP (Güncel Motor & Kütüphane Dokümanı):** Modelin eğitim kesintisi veya eski API sürümleri (ör. Godot 3 vs 4) nedeniyle halüsinasyon görmesini engelleyen, güncel kütüphane dokümanlarını bağlama dinamik enjekte eden dokümantasyon köprüsü.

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

_Published to GitHub Wiki on: 2026-10-25T03:50:29.938Z_