# RFC-005: Language-Specific Clean Architecture and Anti-Spaghetti Guardrails Engine — Sistem Mimarisi

## Living Memory (Three Bullets)
• Temize çekilmiş kanonik sistem mimarisi.
• Demir Kafes kuralları ve test kapılarıyla doğrulanmış üretim spesifikasyonu.
• Sıfır-yanılma (zero-hallucination) garantili resmi teknik referans.

## Detailed Context
# 🏛️ RFC-005: Language-Specific Clean Architecture and Anti-Spaghetti Guardrails Engine — Sistem Mimarisi

## 1. 📐 Sistem Mimarisi ve Bileşen Topolojisi (Topology)
Yapay zeka modelleri kod yazarken veya hata çözerken sıklıkla geçici yamalar (band-aid fixes), 'any' hileleri, doğrudan üst düğüm erişimleri (`$"../../"`) ve iç içe spagetti yapılar üretebilmektedir. Bu durum teknik borç yaratmakta ve kod kalitesini düşürmektedir.

RFC-005, iki katmanlı hibrit bir kalkan getirir:
1. **Dinamik Mimarili Görev Kılavuzu (Dynamic Prompt Constitution):** Ajanlara görev atanırken hedeflenen dile (Godot 4 Bileşen Mimarisi veya TypeScript Temiz Alan Modeli) özel temiz kod anayasasının prompta cerrahi olarak eklenmesi.
2. **Deterministik Demir Kafes Denetim Kapısı (Anti-Spaghetti AST Gates):** Kod commit edilmeden önce spagetti, yutulan hatalar, 'any' ve sıkı düğüm bağımlılıklarını yakalayıp reddeden kural seti.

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

_Published to GitHub Wiki on: 2026-11-06T16:00:05.280Z_