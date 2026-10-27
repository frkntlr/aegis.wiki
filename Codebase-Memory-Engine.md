# 5-Katmanlı Kod Tabanı Hafıza Motoru (Codebase Memory Engine)

## Living Memory (Three Bullets)
• 5 Katmanlı Cerrahi Hafıza: AST İskeleti, İlişkisel Çizge, Context7 Dokümantasyonu, Demir Kafes ve LRU Watcher.
• Symbiotic Substrate 2.0: Bounded Depth Transitive Type Closure, Nominal Opaque Stubbing ve %90-95 token tasarrufu.
• Proaktif Sözleşme Kayması Radarı (aegis deps:drift): O(1) streaming CRLF-invariant lockfile hashi ve ekosistem izolasyonu (metadata.lock).

## 🧠 5-Katmanlı Kod Tabanı Hafıza Motoru

Aegis, LLM modellerinin büyük kod depolarında yaşadığı en büyük handikap olan **context bloat** ve **context drop** (bağlam unutma) sorununu çözmek için `@aegis/ast-skeleton` çekirdeğinde 5 katmanlı bir hafıza mimarisi uygular.

```
┌─────────────────────────────────────────────────────────────────┐
│ Layer 5: In-Memory LRU Buffer & Incremental Watcher Daemon      │
├─────────────────────────────────────────────────────────────────┤
│ Layer 4: Deterministik Demir Kafes Rules & Surgical Diff Budget │
├─────────────────────────────────────────────────────────────────┤
│ Layer 3: Context7 Real-time Ground Truth & Contract Drift Radar │
├─────────────────────────────────────────────────────────────────┤
│ Layer 2: Relational Call-Graph, Signals & Scene Topology        │
├─────────────────────────────────────────────────────────────────┤
│ Layer 1: Polyglot AST Skeletons & Bounded Transitive Closure    │
└─────────────────────────────────────────────────────────────────┘
```

---

### 1. Katman 1: Çok Dilli AST İskeletleme & Bounded Transitive Type Closure
Ham kod dosyalarındaki fonksiyon gövdelerini atar; yalnızca tip, arayüz, sınıf, metot imzaları ve JSDoc açıklamalarını korur.
- **Desteklenen Diller:** TypeScript, JavaScript, GDScript, Python, Rust, C/C++, Go ve Godot `.tscn` sahneleri.
- **Symbiotic Substrate 2.0 (Transitive Type Closure):**
  - **1. Derece Somut Tipler:** Fonksiyonun parametre ve dönüş tiplerinin somut bildirimleri açılır.
  - **Nominal Opaque Stubbing:** 2. ve 3. derece geçişli tipler tek satırlık markalı stübler (`export type T = { readonly __opaque: 'T' }`) olarak katlanır.
  - **Barrel Re-Export Çözümleme:** `export { X } from ...` ve `export * from ...` yapıları taranarak gerçek deklarasyon bulunur.
  - **Global Type Shield:** `Buffer`, `URL`, `ReadableStream`, `Headers`, `AbortSignal` gibi standart runtime tipleri stüblenmeye karşı korunur.
  - **50 Satır Devre Kesici:** Tip deklarasyonları 50 satırı aştığında token frenine basılarak bağlam korunur.

---

### 2. Katman 2: İlişkisel Çağrı Çizgesi & Çapraz Referans Haritası
Statik kod yapısını canlı bir ilişki grafına dönüştürür (`aegis trace`, `aegis graph:scan`):
- **Upstream & Downstream:** Bir fonksiyonu kimin çağırdığı (callers) ve fonksiyonun kimi çağırdığı (callees) haritalandırılır.
- **Patlama Yarıçapı (Blast Radius):** Yapılan bir değişikliğin depodaki hangi dosyaları etkileyeceği anlık hesaplanır.
- **Godot Sinyal ve Sahne Bağlantıları:** GDScript sinyalleri ile `.tscn` sahne düğümleri arasındaki dinamik bağlantılar taranır.

---

### 3. Katman 3: Context7 Canlı Kütüphane Dokümantasyonu & Contract Drift Radar
Yapay zekâ modellerinin kütüphane API'lerini ezbere uydurmasını engellemek için Context7 zemin doğrulaması ve Contract Drift Radar uygulanır:
- **Resmi Güncel Belgeler:** Godot, React, TypeScript, Fastify vb. kütüphanelerin resmi zemin gerçeği hafızaya bağlanır.
- **Contract Drift Radar (`aegis deps:drift`):**
  - Bağımlılık kilit dosyalarındaki versiyon kaymalarını kod yazılmadan önce proaktif olarak denetler.
  - `CrlfNormalizerStream` ile Windows ve Linux ortamlarında satır sonu bayt farklarını (`\r\n` vs `\n`) normalize ederek sahte drift alarmlarını sıfırlar.
  - Kaldırılan metotlar, parametre sayısı ve dönüş tipi değişiklikleri önceden tespit edilerek ajan uyarılır ya da iş bloke edilir.
- **Multi-Language Metadata Manager (`metadata.lock`):**
  - `npm`, `godot` ve `nuget` ekosistemleri izole delta önbellekleriyle bağımsız takip edilir.

---

### 4. Katman 4: Deterministik Demir Kafes & Diff Bütçeleme
Ajan bir dosyayı değiştirmeden önce, hafıza motoru dosyanın kalan satır bütçesini ve fonksiyon limitlerini hesaplar:
- Dosya için maksimum 300 satır kotası.
- Fonksiyon için maksimum 40 satır kotası.
- Cerrahi Unified Diff bütçesi aşılacaksa işlem Git kancasında engellenir.

---

### 5. Katman 5: Bellek İçi LRU Önbellek & Artımlı Dosya İzleyici
`aegis memory:watch` komutu arka planda çalışarak dosya sistemindeki değişiklikleri yakalar:
- Dosya kaydedildiği an hash kontrolü yapılır.
- Sadece değişen sembollerin AST grafı artımlı (incremental) olarak yenilenir.
- 0-token maliyetle güncel kalır.

---
_Published to Aegis Living Memory on: 2026-10-27T03:55:00.000Z_
