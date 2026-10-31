# Mimari Spesifikasyon: Deterministik Demir Kafes & Çoklu Kalite Kapıları

## Living Memory (Three Bullets)
• Anayasal Demir Kafes: Maks 300 satır/dosya, maks 40 satır/fonksiyon, maks 10 karmaşıklık ve cerrahi diff.
• Fast-Stat Cache Radarı (RFC-032), %70 Mutasyon Test Kapısı, Değişmez Kâhin ve Kanıt Tabanlı Triyaj.
• Kapsanan Kararlar: RFC-005, RFC-009, RFC-011, RFC-012, RFC-024, RFC-032, RFC-047, RFC-048, RFC-049 ve RFC-050 (Sözleşme Paritesi, Headless Preload & Büyük Veri Diff Filtresi).

## 🛡️ Mimari Spesifikasyon: Deterministik Demir Kafes & Kalite Kapıları

Aegis, LLM tabanlı yazılım üretiminde kontrolsüz kod şişmesi (bloat), sahte test geçişleri ve regresyonları önlemek için deterministik ve anayasal kalite kalkanları uygular. Bu spesifikasyon; RFC-005, RFC-009, RFC-011, RFC-012, RFC-024 ve RFC-032 kararlarının sentezidir.

```mermaid
flowchart TD
  CODE["Ajan Tarafından Üretilen Kod / Diff"] --> STAT["1. Fast-Stat Cache Radarı (<10ms)"]
  STAT --> CAGE["2. Demir Kafes Kuralları (300/40/10)"]
  CAGE --> ORACLE["3. Değişmez Kâhin (Test Tahrif Engeli)"]
  ORACLE --> MUT["4. %70 Mutasyon Test Kapısı (aegis mutate)"]
  MUT --> MM["5. Multimodal Kapı: Demir Kafes + Playtest"]
  MM --> PASS["✅ Onaylandı & Merge Pipeline"]
```

---

### 1. Deterministik Demir Kafes Anayasası (RFC-012)
Tüm kaynak kodlar Git hooklarında (`pre-commit`, `pre-push`) ve CLI denetiminde (`aegis cage:check`) 4 temel kurala göre denetlenir:
1. **Azami 300 Satır / Dosya:** Dosya büyüdüğünde modüler alt parçalara ayrılmalıdır.
2. **Azami 40 Satır / Fonksiyon:** Uzayan fonksiyonlar cerrahi yardımcı parçalara bölünmelidir.
3. **Azami 10 Karmaşıklık (Cyclomatic Complexity):** Aşırı iç içe dallanmalar reddedilir.
4. **Cerrahi Birleşik Farklar (Surgical Diffs):** Tam dosya yeniden yazımı (full rewrite) yasaktır; sadece cerrahi unified diff kabul edilir.

---

### 2. Fast-Stat Cache Radarı (RFC-032) & Kanıt Tabanlı Triyaj (RFC-024)
- **Fast-Stat Cache Radarı:** Değişmeyen dosyaları diskten okumak yerine mtime hash önbelleğiyle 10ms altında doğrular; 400+ dosyalık monorepolarda bile 0ms gecikmeyle sonuçlanır.
- **Kanıt Tabanlı Bug Triyajı (`aegis triage`):** Sıfır yanlış alarm prensibiyle çalışır; somut motor çıktısı veya yığın izi kanıtı olmayan varsayımsal hata raporlarını eler.

---

### 3. %70 Mutasyon Test Kapısı & Değişmez Kâhin (RFC-009, RFC-005)
- **Mutasyon Test Kapısı (`aegis mutate <file>`):** Kod mantığındaki operatörleri mutasyona uğratarak test paketinin mutantların **en az %70'ini yakalayıp öldürmesini** zorunlu kılar.
- **Değişmez Kâhin (`ImmutableOracle`):** Ajanların test assertion'larını gevşetmesini veya sahte geçiş (`assert.ok(true)`) eklemesini statik analizle tespit eder ve engeller.
- **RTK (Response Token Killer) Sıkıştırıcı (`aegis rtk:compress`):** Terminal ve test loglarındaki gereksiz satırları temizleyerek %90 prompt token tasarrufu sağlar.

---

### 4. Poliglot Test Tahrif Radarı & Runaway Diff Güvenliği (RFC-047)
- **Çoklu Dil Test Tahrif Kalkanı (`ImmutableOracle`):** Yalnızca TS/JS değil, C# (`*Test.cs`, `*Tests.cs`) ve Go (`*_test.go`) test dosyalarının değiştirilmesini de tespit eder; ajanların başarısız testleri silmesini veya yumuşatmasını engeller.
- **Boşluk-Bağımsız Sahte İfade Denetimi:** Rastgele iç boşluklar (`expect( true ).toBe( true )` veya `Assert.True( true )`) içeren sahte assertion'lar regex katmanında yakalanır.
- **Sıfır Tabanlı Runaway Diff Dedektörü (`CompoundingErrorChecker`):** İlk adımda 0 diff ile başlayan temiz committen sonra yaşanan kontrolsüz diff patlamaları (>60 satır) anında `RUNAWAY_DIFF` uyarısıyla durdurulur.

---

### 5. Poliglot Mutasyon Kapısı & Proaktif Kilit İzolasyonu (RFC-048)
- **Poliglot Mantık ve Eşitlik Mutasyonu (`MutationGate`):** JavaScript, TypeScript ve Python dillerinde eşitlik operatörleri (`==` <-> `!=`), Python boolean (`True` <-> `False`) ve mantık bağlaçları (`and` <-> `or`) çift yönlü mutasyona uğratılır.
- **Satır Düzeyinde Mutant Dedüplikasyonu:** Aynı kaynak satırında üretilen özdeş mutasyonlar (`applyRulesToLine`) deduplicate edilerek gereksiz test koşturmaları elenir ve mutasyon puanı doğruluğu korunur.
- **Proaktif Modüler Kilit Depolama (`LockPersistence`):** `WorktreeManager` içerisinden atomik dosya kilitleme ve bozulma kurtarma mantığı `LockPersistence` sınıfına ayrıştırılarak 300 satırlık Demir Kafes tavanı proaktif olarak güvenceye alınır (<225 satır).

---

### 6. Proaktif Mimari Cephe (Facade) Ayrıştırması & AST Klonlama Optimizasyonu (RFC-049)
- **Proaktif Demir Kafes Kalkanı:** 300 satır tavanına yaklaşan kritik dosyalar modüler cephelere ayrıştırılmıştır:
  - `dialogue-engine.ts` (288 satır -> 239 satır) -> `DialogueSessionStore` (`session-store.ts`)
  - `dashboard-server.ts` (287 satır -> 216 satır) -> `SseBroadcastHub` (`sse-hub.ts`)
  - `godot-command.ts` (287 satır -> 205 satır) -> `handleGodotInspect` (`godot-inspect-command.ts`)
  - `aegis.ts` (282 satır -> 70 satır) -> `commandMap` (`command-registry.ts`)
  - `live-adapter.ts` (280 satır -> 230 satır) -> `GitHubHttpClient` (`github-http-client.ts`)
- **AST Sembol Klonlama Optimizasyonu (`SymbolIndexer.loadCacheData`):** `JSON.parse(JSON.stringify(data))` yerine yerel `structuredClone(data)` API'sine geçilerek bellek ve GC baskısı optimize edilmiştir.

---

### 7. Sözleşme Paritesi Doğrulayıcısı & Headless Preload Güvencesi (RFC-050)
- **AST Sözleşme Paritesi Kalkanı (`ContractParityVerifier`):** Monolitik bir sınıf Demir Kafes limitlerine (<300 satır) uydurulmak için parçalandığında, eski sınıfın tüm genel metotlarının, sinyallerinin ve dışa aktarılan özelliklerinin Facade veya alt modüllerde eksiksiz korunduğunu doğrular. Tek bir metot kaybında refactoring reddedilir (`CONTRACT_PARITY_VIOLATION`).
- **Demir Kafes Kuralı `GD_010_HEADLESS_PRELOAD_SAFETY`:** Godot 4 headless derleme sırasında çıplak `class_name` erişimlerinin neden olduğu yükleme sırası yarış koşullarını önler; çapraz delege sınıflarında açık `preload("res://...")` tanımını zorunlu tutar.
- **Büyük Pişmiş Veri Diff Filtresi (`isBakedDataArtifact`):** `data/baked/*`, `content_pack.json` ve `.cache.json` gibi derlenmiş devasa JSON dosyalarını kaynak kod diff'lerinden ayırır; `FULL_FILE_REWRITE` ve `RUNAWAY_DIFF` sahte alarmlarını ortadan kaldırır.

---

### 💻 Kalite Kapıları Komut ve MCP Referansı
| Komut / MCP Aracı | Görev |
|---|---|
| `aegis contract:verify <orig> <facade> [subs...]` | Monolit parçalamalarında %100 kamu sözleşme paritesini doğrular. |
| `aegis cage:check [dir]` (`cage_check`) | Kaynak kodları Demir Kafes (300/40) kurallarına göre denetler. |
| `aegis verify:task [file]` | Multimodal kalite kapısını (Demir Kafes + Playtest) çalıştırır. |
| `aegis mutate <file>` | %70 Mutasyon Test Kapısını çalıştırır. |
| `aegis triage [dir]` (`triage`) | Kanıt tabanlı sıfır sahte alarmlı hata triyajı yapar. |
| `aegis rtk:compress` (`rtk_compress`) | Terminal/test loglarını %90 sıkıştırır. |
| `aegis budget:inspect <file>` (`budget_inspect`) | Dosya ve fonksiyon satır bütçesi kota durumunu inceler. |

_Published to Aegis Living Memory on: 2026-10-28T03:06:11.031Z_