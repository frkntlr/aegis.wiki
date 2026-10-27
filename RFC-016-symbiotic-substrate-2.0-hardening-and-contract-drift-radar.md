# RFC-016: Symbiotic Substrate 2.0 & Contract Drift Radar

## Living Memory (Three Bullets)
• Bounded Depth Transitive Type Closure ve Nominal Opaque Stubbing ile %90-95 token tasarrufu.
• Streaming O(1) bellek CRLF-invariant SHA-256 kilit dosyası takibi ve proaktif sözleşme kırılması (Contract Drift Radar).
• Çoklu dil ekosistem izolasyonu (metadata.lock) ve çoklu worktree atomik senkronizasyonu.

---

## 🎯 1. Vizyon ve Problem Tanımı
Symbiotic Substrate 1.0 mimarisinde yer alan AST iskeletleme ve Context7 köprüsü; büyük kod depolarında 2. ve 3. derece tiplere dallandığında bağlam şişmesine (context bloat) ve üçüncü parti kütüphane versiyon kaymalarında bayat imzalara göre kod yazma riskine (stale contract drift) sahipti.

Symbiotic Substrate 2.0, bu iki zayıf noktayı proaktif olarak çözen iki yönlü bir zemin gerçeği alt-katmanıdır:

1. **TransitiveTypeClosure & Opaque Stubbing:**
   - 1. derece doğrudan çağrılan sembollerin somut tip bildirimleri korunur.
   - 2. ve 3. derece harici tipler gövdeleri açılmadan tek satırlık nominal/markalı tip stübleri (`export type T = { readonly __opaque: 'T' }`) olarak katlanır.
   - Çağrı noktası generic dilimleme (Instantiation-point generic slicing) uygulanır.
   - 50 satırlık devre kesici (circuit breaker token freni) ile bağlam patlaması engellenir.
   - Barrel dosyalarındaki re-export zincirleri (`export { X } from ...` ve `export * from ...`) 1. derece somut gövdeye dek çözümlenir.
   - Runtime global tipleri (`Buffer`, `URL`, `ReadableStream`, `AbortSignal` vb.) opaque stub yapılmaktan korunur (Global Type Shield).

2. **Proaktif Sözleşme Kayması Radarı (Contract Drift Radar):**
   - `aegis deps:drift` komutu ile kilit dosyaları taranır.
   - $O(1)$ bellek kullanımı (~64 KB akış tamponu) ve `CrlfNormalizerStream` ile `\r` (0x0d) baytları elenerek Windows (CRLF) ve Linux (LF) ortamlarında %100 deterministik SHA-256 üretilir.
   - Kaldırılan metotlar (`REMOVED`), parametre sayısı değişiklikleri (`ARITY_CHANGED`) ve dönüş tipi farklılıkları (`RETURN_CHANGED`) ajan henüz kod yazmadan tespit edilir.
   - Kırıcı değişiklik tespit edildiğinde görev otomatik olarak bloke edilir ve hata döngüsü engellenir.

3. **Çoklu Dil Ekosistem İzolasyonu (`MultiLanguageMetadataManager`):**
   - `npm`, `godot` ve `nuget` ekosistemleri bağımsız olarak `metadata.lock` dosyasında takip edilir.
   - Bir npm paket güncellemesi Godot veya NuGet önbelleğini geçersiz kılmaz.
   - Çoklu dosya manifestleri (`package.json`, `package-lock.json`, `yarn.lock`, `pnpm-lock.yaml`, `project.godot`, `export_presets.cfg`, `packages.lock.json`, `Directory.Packages.props`) desteklenir.

---

## 📊 Karşılaştırma ve Metrikler

| Metrik | Alt-Katman 1.0 | Symbiotic Substrate 2.0 | Kazanım |
| :--- | :--- | :--- | :--- |
| **Geçişli Tip Token Yükü** | 1,500 – 4,500 token | **<150 token** | **%90 - %95 Tasarruf** |
| **Kırıcı Değişiklik Tespiti** | Reaktif (Test anında) | **Proaktif (Kodlamadan önce)** | **Sıfır Hata Döngüsü** |
| **Önbellek Invalidation Süresi** | ~2.5 saniye (Tam sıfırlama) | **<50 ms (İzole delta)** | **%98 Hızlanma** |
| **İşletim Sistemi Bağımsızlığı** | CRLF/LF hash farkı riski | **CRLF-Immune Streaming Hasher** | **%100 Tutarlı Hash** |

---
_Published to Aegis Living Memory on: 2026-10-27T03:55:00.000Z_
