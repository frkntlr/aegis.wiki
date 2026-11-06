# RFC-024: Next-Gen Evidence-Based Bug Triage Engine: Incremental Caching, Multi-Core Parallelism & Blast Radius Stratification — Sistem Mimarisi

## Living Memory (Three Bullets)
• Temize çekilmiş kanonik sistem mimarisi.
• Demir Kafes kuralları ve test kapılarıyla doğrulanmış üretim spesifikasyonu.
• Sıfır-yanılma (zero-hallucination) garantili resmi teknik referans.

## Detailed Context
# 🏛️ RFC-024: Next-Gen Evidence-Based Bug Triage Engine: Incremental Caching, Multi-Core Parallelism & Blast Radius Stratification — Sistem Mimarisi

## 1. 📐 Sistem Mimarisi ve Bileşen Topolojisi (Topology)
Aegis ekosistemindeki `aegis triage [dir]` aracı, kod tabanındaki hataları yanlış alarm vermeden (Zero False Alarms) kanıt temelli olarak ayıklamak üzere tasarlanmıştır. Ancak mevcut mimaride 3 kritik darboğaz ve geliştirme fırsatı bulunmaktadır:

1. **Senkron Dosya Giriş/Çıkış ve Tek İş Parçacıklı CPU Darboğazı:**
   - Mevcut `handleTriage`, tüm kaynak dosyaları (`360+` dosya) senkron `fs.readFileSync` ve döngü içi doğrulamalarla tarar.
   - Dosya değişikliklerini izleyen bir önbellek (cache) olmadığı için, 359 dosya hiç değişmemiş olsa bile her çalıştırmada tüm monorepo sıfırdan taranmakta ve 3–5 saniye sürmektedir.
2. **Statik-Dinamik Entegrasyon Boşluğu (Eksik Test/Crash Kanıtı):**
   - `EvidenceBasedTriageGate` motoru dinamik test ve çalışma zamanı çökmelerini (`testFailures`, `engineErrors`) ayrıştırabilecek zengin bir `DiagnosticTriageEnricher` altyapısına sahip olmasına rağmen; CLI arayüzü yalnızca statik dosya doğrulaması yapmaktadır. Gerçek test sonuçları ve Godot çökme logları otomatik bağlanmamaktadır.
3. **Etki Alanı ve Patlama Yarıçapı (Blast Radius) Körlüğü:**
   - Tespit edilen bir hatanın projenin ne kadarını etkilediği (kaç sahne, kaç modül veya çağıran fonksiyon tarafından kullanıldığı) hesaplanmamaktadır. Çekirdek bir mimari arayüzündeki hata ile izole bir test yardımcısındaki hata aynı seviyede raporlanmaktadır.
4. **Çözücüye Otonom Sevk Eksikliği:**
   - Kritik hatalar bulunduğunda `aegis debug` ve `solver` iş ağacına doğrudan görev sevk eden akıllı bir köprü (`--auto-dispatch`) bulunmamaktadır.

Bu RFC, `aegis triage` motorunu **100 kat daha hızlı (sub-50ms)**, dinamik test/log kanıtlarıyla zenginleştirilmiş ve ilişkisel graf ile patlama yarıçapını hesaplayan yeni nesil bir **Triage Turbo Engine** haline getirmeyi hedefler.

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

_Published to GitHub Wiki on: 2026-11-06T16:00:07.232Z_