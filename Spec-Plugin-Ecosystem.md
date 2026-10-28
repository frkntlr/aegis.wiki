# Mimari Spesifikasyon: Eklenti Ekosistemi, Dinamik Çalışma Zamanı Yükleyici & Şablonlayıcı

## Living Memory (Three Bullets)
• Eklenti Ekosistemi: Çekirdek motor ile araçların ayrıştırılması, bağımsız depolama ve JIT bildirimsel MCP araç keşfi.
• Dinamik Yükleyici & Güvenlik: Dual-path ESM/CJS çözünürlüğü, Duck-typing sözleşme doğrulaması, debounced (300ms) RCU hot-reload ve 10s Circuit Breaker zaman aşımı koruması.
• Kapsanan Kararlar: RFC-036 (Ayrık Eklenti Mimarisi), RFC-037 (Dinamik Eklenti Mimarisi & JIT Aktivasyonu) ve RFC-038 (Dinamik Harici Eklenti Yükleyici, Şablonlayıcı & Çoklu Kalite Kapısı Substratı).

## 🧩 Mimari Spesifikasyon: Eklenti Ekosistemi & Dinamik Yükleyici

Aegis, monolitik bir araç yığını yerine, her projenin sadece ihtiyaç duyduğu araç ve kalite kapılarını sıfır gereksiz token maliyetiyle yükleyen, dinamik ve harici bir eklenti ekosistemine sahiptir. Bu spesifikasyon; RFC-036, RFC-037 ve RFC-038 kararlarının kanonik sentezidir.

```mermaid
flowchart TD
  subgraph Core["Aegis Çekirdek Motoru (@aegis/cli & @aegis/orchestrator)"]
    DYN["McpDynamicRegistry"]
    REG["PluginRegistry"]
    RADAR["ProjectFingerprintRadar (.aegis/config.json)"]
    WATCH["Debounced FS Watcher (300ms)"]
    CB["Circuit Breaker (10s Timeout)"]
    QGA["QualityGateAggregator (2000ms Budget)"]
  end

  subgraph Loader["Dinamik Modül Yükleyici (PluginModuleLoader)"]
    CJS["createRequire() (CJS / node_modules)"]
    ESM["pathToFileURL() (ESM / Yerel Dosyalar)"]
    DUCK["Duck-Typing Sözleşme Doğrulayıcı (AegisPlugin)"]
  end

  subgraph Scaffolding["Eklenti Şablonlayıcı (aegis plugin create)"]
    GEN["PluginScaffoldingGenerator"]
    PKT["package.json & tsconfig.json"]
    CODE["src/index.ts & src/index.test.ts"]
  end

  subgraph Plugins["Harici & Yerel Eklentiler"]
    P_GODOT["@aegis/plugin-godot"]
    P_EXT["Harici Eklenti (aegis-plugin-*)"]
  end

  RADAR --> DYN
  WATCH -->|Canlı Değişiklik| DYN
  DYN --> Loader
  Loader --> CJS
  Loader --> ESM
  CJS --> DUCK
  ESM --> DUCK
  DUCK --> REG
  REG --> CB
  REG --> QGA
  GEN --> PKT
  GEN --> CODE
  DUCK --> Plugins
```

---

### 1. Ayrık Eklenti Mimarisi & JIT Aktivasyonu (RFC-036 & RFC-037)
- **`@aegis/plugin-api` Temel Sözleşmesi:** Tüm eklentiler `AegisPlugin`, `McpToolDefinition` ve `CustomQualityGate` tiplerini uygulayan bağımsız modüllerdir.
- **JIT Bildirimsel Keşif:** Proje kökündeki işaretçi dosyalar (`project.godot`, `package.json`, `requirements.txt`) veya `.aegis/config.json` dosyasındaki eklenti bildirimleri üzerinden otomatik olarak tespit edilir.
- **Sıfır-Token Tasarrufu:** Aktif olmayan ekosistemlere ait MCP araçları yapay zekanın sistem istemine (prompt) eklenmez; bağlam penceresi ve token tüketimi %40-80 oranında korunur.

---

### 2. Çift Yollu Dinamik Yükleyici & Duck-Typing Doğrulaması (RFC-038)
- **Dual-Path Modül Çözümleme (`PluginModuleLoader`):** Hem npm paketleri (`node_modules`) `createRequire` ile, hem de yerel dosya yolları (`./plugins/my-plugin.js`) `pathToFileURL` ESM importu ile deterministik olarak yüklenir.
- **Duck-Typing Doğrulaması (`validatePluginContract`):** Farklı `node_modules` dizinlerindeki sembol uyumsuzluklarını önlemek için katı `instanceof` yerine yapısal `id`, `name`, `version`, `detect` ve `getMcpTools` imzaları denetlenir.
- **Sürüm Uyumluluğu:** Eklentinin gerektirdiği çekirdek sürümü (`peerDependencies` veya `aegis.coreVersion`), Aegis çalışma zamanı sürümü ile semver kurallarına göre doğrulanır.

---

### 3. Çoklu Kalite Kapısı Birleştirme (`QualityGateAggregator`)
- **Eklenti Kalite Kapıları (`getQualityGates`):** Her eklenti projeye özgü özel mimari ve kod kalite kapıları tanımlayabilir (`Demir Kafes` uzantıları, oyun motoru kontrolleri vb.).
- **2000ms Uyarlamalı Bütçe:** Her bir kalite kapısı `Promise.race` ve `unref` zamanlayıcı ile koşturulur. 2000ms sınırını aşan kapılar kilitlenmeyi engellemek için güvenle zaman aşımına uğratılır.
- **Multimodal Entegrasyon:** `aegis cage:check` ve `aegis verify:task` komutları yerleşik kontrollerin ardından eklenti kalite kapılarını şeffafça çalıştırır.

---

### 4. Canlı Hot-Reload, İsim Alanı Koruması & Circuit Breaker (RFC-038)
- **300ms Debounced FS Watcher:** `.aegis/config.json` dosyasındaki değişiklikler 300 milisaniye debounced watcher ile dinlenir.
- **Atomik RCU Swap (`replacePlugins`):** Yeni eklenti haritası arka planda doğrulandıktan sonra tek bir atomik referans atamasıyla devreye alınır; çalışan çağrılar kesintiye uğramaz.
- **İsim Alanı Çakışma Koruması (`ToolNameCollisionError`):** Farklı eklentilerin aynı isimde MCP aracı kaydetmesi durumunda açık bir hata fırlatılarak sessiz araç ezilme felaketleri önlenir.
- **10s Circuit Breaker Zaman Aşımı (`ToolExecutionTimeoutError`):** Harici bir eklenti sonsuz döngüye girdiğinde veya tıkandığında 10 saniye içinde zaman aşımına uğratılarak MCP sunucu döngüsünün donması engellenir.

---

### 5. CLI Eklenti Yönetimi & Şablonlayıcı
| Komut | Parametreler | Görev |
|---|---|---|
| `aegis plugin list` | Yok | Yüklü ve aktif eklentileri, sürümlerini ve durumlarını listeler. |
| `aegis plugin add <name>` | `<name>` (paket/yol) | Projeye yeni bir eklenti ekler ve `.aegis/config.json` dosyasına işler. |
| `aegis plugin remove <id>` | `<id>` | Eklentiyi devreden çıkarır ve konfigürasyondan kaldırır. |
| `aegis plugin info <id>` | `<id>` | Eklenti ayrıntılarını, sağladığı MCP araçlarını ve kalite kapılarını gösterir. |
| `aegis plugin create <name>` | `<name>`, `[--dir <path>]` | TypeScript, test paketi ve Demir Kafes uyumlu yeni bir eklenti iskeleti üretir. |
