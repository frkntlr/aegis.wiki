# RFC-018: Autonomous Deep Research Loop & Freshness Pruning Substrate — Sistem Mimarisi

## Living Memory (Three Bullets)
• Temize çekilmiş kanonik sistem mimarisi.
• Demir Kafes kuralları ve test kapılarıyla doğrulanmış üretim spesifikasyonu.
• Sıfır-yanılma (zero-hallucination) garantili resmi teknik referans.

## Detailed Context
# 🏛️ RFC-018: Autonomous Deep Research Loop & Freshness Pruning Substrate — Sistem Mimarisi

## 1. 📐 Sistem Mimarisi ve Bileşen Topolojisi (Topology)
Aegis'in 5-Katmanlı Kod Tabanı Belleği (Codebase Memory) ve `UnifiedKnowledgeOracle` mimarisi (RFC-017), harici Chromium bağımlılığını ortadan kaldırarak sıfır indirmeli saf HTTP istemcisine kavuşmuştur. Ancak otonom bilgi üretim ve yaşam döngüsü yönetiminde 5 kritik açık tespit edilmiştir:

1. **Derin Analiz ve Asenkron Polling Eksikliği:** Mevcut motor sadece yüzeysel `mode: fast` (~30 saniye) çalışmaktadır. 40+ teknik kaynağı tarayan 3-5 dakikalık `mode: deep` araştırmalarında CLI zaman aşımı, soket kopması ve terminal kilitlenmesi riskleri bulunmaktadır.
2. **50-Kaynak Sınırı ve Kotanın Patlaması (Quota Exhaustion):** Google NotebookLM'in defter başına azami 50 kaynak sınırı vardır. Her derin araştırma 40 ayrı link eklerse 2. aramada defter dolacak ve API `RESOURCE_EXHAUSTED` hatası verecektir. Ayrıca dağınık web linkleri zemin bilgisinde (grounding context) çöp bilgiye (noise bloat) yol açacaktır.
3. **Kopuk Bilgi Döngüsü (Unclosed Ingestion Loop):** Yapılan araştırmalar defterin kalıcı indeksine aktarılmadığı için, sonraki `nlm:query` sorgularında yapay zeka bu taze araştırmayı görememektedir.
4. **Bilgi Eskimesi ve Yıkıcı Silme Riski (Knowledge Drift & Amnesia):** Eski mimari dokümanlar defterde kaldığında LLM çelişkili yanıtlar üretmektedir. Ancak sadece "tarih eski" diye körlemesine silme yapılırsa kurucu mimari dokümanlar (`RFC-001`, Anayasa) silinip projenin hafızası kaybolabilir.
5. **Oturum Düşmesi ve Ajan Çakışması (In-Flight Auth Expiry & Race Conditions):** 4 dakikalık derin araştırma sırasında oturum çerezi süresi dolabilmekte; eşzamanlı çalışan worktree ajanları (`solver`, `qa`) aynı defter üzerinde yarış durumuna (race condition) girebilmektedir.

Bu RFC; **5 Güvenlik Kalkanı (5-Shield Architecture)** ile donatılmış sıfır Chromium bir derin araştırma, kaynak koruma ve tazelik tasfiye motorunu hayata geçirir.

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

_Published to GitHub Wiki on: 2026-11-06T16:01:00.967Z_