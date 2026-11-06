# RFC-012: Demir Kafes Autonomous Architectural Decomposition & Anti-Degradation Engine — Sistem Mimarisi

## Living Memory (Three Bullets)
• Temize çekilmiş kanonik sistem mimarisi.
• Demir Kafes kuralları ve test kapılarıyla doğrulanmış üretim spesifikasyonu.
• Sıfır-yanılma (zero-hallucination) garantili resmi teknik referans.

## Detailed Context
# 🏛️ RFC-012: Demir Kafes Autonomous Architectural Decomposition & Anti-Degradation Engine — Sistem Mimarisi

## 1. 📐 Sistem Mimarisi ve Bileşen Topolojisi (Topology)
Aegis Deterministik Demir Kafes Anayasası, kod karmaşıklığını ve halüsinasyon riskini dizginlemek için iki sert sınır uygular:
- **Azami 300 satır / kaynak dosya**
- **Azami 40 satır / fonksiyon veya metot**

Ancak bu sınırlar aşıldığında sistemin körlemesine ya da mekanik biçimde satır bölmesi (arbitrary line slicing) yapması durumunda şu ciddi riskler ve kalite kayıpları ortaya çıkabilir:
1. **Bilişsel Parçalanma (Cognitive Fragmentation & Micro-File Hell):** Anlamsal bütünlüğü olmayan onlarca 15-20 satırlık dosya türemesi ve LLM bağlam penceresinin dosya takibiyle boşa harcanması.
2. **Kapsam ve Durum Yırtılması (Scope & Invariant Rupture):** Sınıf içi `private` alanların dışarı saçılması, enkapsülasyonun bozulması ve durum tutarsızlıkları.
3. **Döngüsel Bağımlılık Sarmalı (Circular Dependency Spaghetti):** Ayrıştırılan parçaların birbirini karşılıklı import etmesiyle çalışma zamanı çökmeleri.
4. **Boş Sarmalayıcı Halüsinasyonu (Hollow Wrapper Hallucination):** Sadece satır sınırını tutturmak için yapılan sahte ara çağrılar (passthrough wrappers).

Bu RFC, Demir Kafes sınırları zorlandığında kodun mantık hataları ve kalite kaybı yaşamadan **POP (Protocol-Oriented Programming)**, **Delegasyon**, **Strateji** ve **Cerrahi Ayrıştırma** kalıplarıyla güvenli ve modüler biçimde yeniden yapılandırılmasını sağlayan Otonom Mimari Ayrıştırma Motorunu tanımlar.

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

_Published to GitHub Wiki on: 2026-11-06T17:39:42.373Z_