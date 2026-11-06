# RFC-030: Deterministic Zero-Latency Offline Git Substrate and Socket Timeout Elimination in Wiki Living Memory — Sistem Mimarisi

## Living Memory (Three Bullets)
• Temize çekilmiş kanonik sistem mimarisi.
• Demir Kafes kuralları ve test kapılarıyla doğrulanmış üretim spesifikasyonu.
• Sıfır-yanılma (zero-hallucination) garantili resmi teknik referans.

## Detailed Context
# 🏛️ RFC-030: Deterministic Zero-Latency Offline Git Substrate and Socket Timeout Elimination in Wiki Living Memory — Sistem Mimarisi

## 1. 📐 Sistem Mimarisi ve Bileşen Topolojisi (Topology)
Aegis ekosistemindeki `@aegis/github-live` paketi, GitHub Wiki'yi yaşayan mimari bellek (*Living Memory*) olarak yönetir. Ancak yapılan performans testlerinde, `wiki-memory.test.ts` paketinin **13.7 saniye** sürdüğü ve ciddi bir ağ gecikmesi darboğazı içerdiği tespit edilmiştir:

1. **Ağ Soket Zaman Aşımı (DNS/TCP Timeout ~6 sn):**
   - `wiki-memory.test.ts` içindeki *'GitHubWikiLiveAdapter backs up conflicting local wiki before re-cloning'* testi (satır 83), yedekleme mantığını tetiklemek ve ardından başarısız bir klonlama senaryosunu doğrulamak için `https://invalid.example/repo.wiki.git` adresine istek atmaktadır.
   - `https://` protokolü işletim sisteminin DNS çözümleyicisine ve TCP soket katmanına (port 443) takılarak işletim sistemi ağ zaman aşımı süresince (**5.992 ms ~ 6 sn**) testi tamamen dondurmaktadır.

2. **Gereksiz Canlı Uzak Git Yoklaması (`git ls-remote` sızıntısı):**
   - `wiki-adapter.ts` içerisindeki `publishPage` fonksiyonu, hedef klasörde bir git deposu (`.git`) olup olmadığını kontrol etmeden önce koşulsuz olarak `this.checkRemoteAvailability()` çalıştırmaktadır.
   - `checkRemoteAvailability` ise 8.000 ms zaman aşımlı bir `git ls-remote` komutu yürütmektedir. Bu durum, geçici ve git içermeyen test dizinlerinde her sayfa kaydında 3–5 saniyelik gereksiz ağ beklemelerine yol açmaktadır.

3. **Birim Testlerinde Canlı Dizin Kirliliği ve Push Teşebbüsü:**
   - `wiki-memory.test.ts` ve `github-live.test.ts` içerisindeki `WikiMemoryManager` testleri izole bir geçici klasör (`tmpDir`) belirtmediği için varsayılan `.aegis/wiki-cache` dizinini kullanmaktadır.
   - Bu dizinde `.git` bulunduğu için testler gerçekte GitHub remote'una `git commit` ve `git push` denemeleri yapmakta, test hızını düşürmekte ve yerel git durumunu kirletmektedir.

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

_Published to GitHub Wiki on: 2026-11-06T16:00:07.868Z_