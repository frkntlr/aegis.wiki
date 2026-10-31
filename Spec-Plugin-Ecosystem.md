# Mimari Spesifikasyon: Eklenti Ekosistemi, Dinamik Çalışma Zamanı Yükleyici & Şablonlayıcı

## Living Memory (Three Bullets)
• Eklenti Ekosistemi: Çekirdek motor ile araçların ayrıştırılması, bağımsız depolama ve JIT bildirimsel MCP araç keşfi.
• Dinamik Yükleyici & Güvenlik: Dual-path ESM/CJS çözünürlüğü, Duck-typing sözleşme doğrulaması, debounced (300ms) RCU hot-reload ve 10s Circuit Breaker zaman aşımı koruması.
• Kapsanan Kararlar: RFC-036 (Ayrık Eklenti Mimarisi), RFC-037 (JIT Aktivasyonu), RFC-038 (Dinamik Harici Yükleyici), RFC-039 (Paket Yöneticisi & Olay Veriyolu), RFC-040 (Dinamik MCP listChanged Protokolü & Çoklu Worktree Mutex'i), RFC-041 (Stdio Akış Sanitizasyonu, Yaşam Döngüsü Olayları, Fail-Closed Worktree Mutex & Süreç Ağacı İmhası) ve RFC-042 (Substrat Açıkları, Mimari Bütünlük, O(1) İndeksleme & Performans Optimizasyonu).

## 🧩 Mimari Spesifikasyon: Eklenti Ekosistemi & Dinamik Yükleyici

Aegis, monolitik bir araç yığını yerine, her projenin sadece ihtiyaç duyduğu araç ve kalite kapılarını sıfır gereksiz token maliyetiyle yükleyen, dinamik ve harici bir eklenti ekosistemine sahiptir. Bu spesifikasyon; RFC-036, RFC-037, RFC-038, RFC-039, RFC-040, RFC-041 ve RFC-042 kararlarının kanonik sentezidir.

```mermaid
flowchart TD
  subgraph Core["Aegis Çekirdek Motoru (@aegis/cli & @aegis/orchestrator)"]
    DYN["McpDynamicRegistry"]
    REG["PluginRegistry"]
    RADAR["ProjectFingerprintRadar (.aegis/config.json)"]
    CATALOG["CapabilityCatalog (JIT Keşif & Token Tasarrufu)"]
    WATCH["Debounced FS Watcher (300ms)"]
    CB["Circuit Breaker (10s Timeout)"]
    QGA["QualityGateAggregator (2000ms Budget)"]
    BUS["AegisEventBus (Tip-Güvenli Pub/Sub & Wildcard)"]
  end

  subgraph Loader["Dinamik Modül Yükleyici (PluginModuleLoader)"]
    CJS["createRequire() (CJS / node_modules)"]
    ESM["pathToFileURL() (ESM / Yerel Dosyalar)"]
    DUCK["Duck-Typing Sözleşme Doğrulayıcı (AegisPlugin)"]
  end

  subgraph Bridge["Poliglot Köprü & Paket Yöneticisi"]
    PMI["PackageManagerInstaller (pnpm / bun / yarn / npm Radarı)"]
    STDIO["SubprocessMcpPluginAdapter (Python/Rust/Go Stdio MCP)"]
  end

  subgraph Scaffolding["Eklenti Şablonlayıcı (aegis plugin create)"]
    GEN["PluginScaffoldingGenerator"]
    PKT["package.json & tsconfig.json"]
    CODE["src/index.ts & src/index.test.ts"]
  end

  subgraph Plugins["Harici, Yerel & Alt Süreç Eklentileri"]
    P_GODOT["@aegis/plugin-godot"]
    P_EXT["Harici Eklenti (aegis-plugin-*)"]
    P_STDIO["Harici Stdio MCP Sunucusu (stdio-mcp)"]
  end

  RADAR --> DYN
  CATALOG -->|JIT Öneri| DYN
  WATCH -->|Canlı Değişiklik| DYN
  DYN --> Loader
  DYN --> STDIO
  Loader --> CJS
  Loader --> ESM
  CJS --> DUCK
  ESM --> DUCK
  DUCK --> REG
  REG --> CB
  REG --> QGA
  REG --> BUS
  GEN --> PKT
  GEN --> CODE
  DUCK --> Plugins
  PMI -->|Auto-Install| P_EXT
  STDIO --> P_STDIO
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
| `aegis plugin add <name>` | `<name>` (paket/yol), `[--no-install]` | Projeye yeni bir eklenti ekler, paket yöneticisini otomatik çalıştırır ve konfigürasyona işler. |
| `aegis plugin remove <id>` | `<id>`, `[--no-install]` | Eklentiyi devreden çıkarır, paket yöneticisiyle kaldırır ve konfigürasyondan siler. |
| `aegis plugin info <id>` | `<id>` | Eklenti ayrıntılarını, sağladığı MCP araçlarını ve kalite kapılarını gösterir. |
| `aegis plugin create <name>` | `<name>`, `[--dir <path>]` | TypeScript, test paketi ve Demir Kafes uyumlu yeni bir eklenti iskeleti üretir. |

---

### 6. Yeni Nesil Eklenti Substratı (RFC-039)
- **Otomatik Paket Yöneticisi Radarı (`PackageManagerInstaller`):** `aegis plugin add <pkg>` ve `remove <pkg>` komutları projedeki lockfile'ları (`pnpm-lock.yaml`, `bun.lockb`, `yarn.lock`, `package-lock.json`) otomatik tarar ve doğru paket yöneticisini (`pnpm add`, `bun add`, `yarn add`, `npm install`) sıfır sürtünmeyle yürütür (`--no-install` opsiyonu ile baypas edilebilir).
- **Evrensel Stdio/Subprocess MCP Köprüsü (`SubprocessMcpPluginAdapter`):** Python, Rust, Go veya C#'ta yazılmış harici Model Context Protocol sunucuları, `.aegis/config.json` içine `{ "id": "my-tool", "type": "stdio-mcp", "command": "python", "args": ["server.py"] }` şeklinde deklare edilerek doğrudan çalıştırılır; `tools/list` ve `tools/call` JSON-RPC köprüsüyle yerel Aegis eklentisi gibi sisteme bağlanır.
- **Otonom AI Yetenek Kataloğu (`CapabilityCatalog` & `aegis_discover_plugins`):** Proje dosya işaretçilerini (`project.godot`, `requirements.txt`, `prisma/schema.prisma` vb.) eşleştirerek yapay zekanın sadece ihtiyaç duyduğu eklentileri çalışma anında (JIT) keşfetmesini ve token tüketimini minimumda tutmasını sağlar.
- **Eklentiler Arası Olay Veriyolu (`AegisEventBus`) & Konfigürasyon Şeması:** Eklentilerin birbirleriyle ve çekirdekle haberleşmesi için tip-güvenli pub/sub ve wildcard `*` olay dağıtımı (`onEvent?(event: AegisEvent)`) ve eklentiye özel `configSchema` sözleşmesi (`pluginsConfig` tabanlı).

---

### 7. Otonom Eklenti Sağlamlaştırma Substratı (RFC-040)
- **Dinamik MCP Araç Protokolü (`listChanged`) & JIT Eyleme Geçirme:** MCP `initialize` el sıkışmasında `capabilities: { tools: { listChanged: true } }` ilan edilir. Eklenti eklendiğinde, kaldırıldığında veya yetenek çözüldüğünde `notifications/tools/list_changed` JSON-RPC yayımı yapılarak Antigravity'nin yeni araçları canlı olarak tanıması sağlanır. `aegis_install_plugin` yetkili MCP aracı ile otonom ajanlar kabuk kısıtlamasına takılmadan JIT kurulum ve aktivasyon gerçekleştirebilir.
- **Subprocess MCP Dayanıklılık Kalkanı (`SubprocessTerminatedError`):** Harici alt süreçler (Python, Rust, Go) için 25 satırlık dairesel stderr tamponu tutulur; süreç beklenmedik şekilde çöktüğünde bekleyen tüm istekler derhal `SubprocessTerminatedError` ile reddedilir (10s devre kesici kilitlenmesi engellenir). `SubprocessMcpConfig` içine eklenen `cwd` ve `env` desteği ile yerel sanal ortamlar (`.venv`, Conda) ve özel ortam değişkenleri alt sürece aktarılır.
- **Canlı Yeniden Yüklemede Zombi Süreç İmhası (`replacePlugins`):** Canlı konfigürasyon değişikliğinde kaldırılan veya değiştirilen eklentiler tespit edilerek `onDestroy()` kancası asenkron olarak çalıştırılır; açık kalan child process'ler, dosya izleyicileri ve soketler temizlenerek zombi süreç sızıntıları tamamen elenir.
- **Çoklu Worktree Paket Yöneticisi Mutex'i (`WorktreeMutex`):** `PackageManagerInstaller.installPluginPackage` ve `uninstallPluginPackage` çağrıları `.aegis/locks/package-manager.lock` mutex'i ile korunur; `experimental/solver` ve `experimental/qa` gibi paralel worktree'lerin aynı anda lockfile (`pnpm-lock.yaml`, `package-lock.json`) üzerinde yarış durumu (race condition) ve `EBUSY` hatası oluşturması önlenir.
- **Kritik Kalite Kapısı Politikası (`failClosed`):** `QualityGate` arayüzüne eklenen `failClosed?: boolean` desteği ile güvenlik, şema veya mimari denetim kapılarında zaman aşımı durumunda varsayılan sessiz geçiş (fail-open) yerine katı ret (`passed: false`) uygulanır.

---

### 8. Üretim Seviyesi Sertleştirme & Hata Onarım Substratı (RFC-041)
- **MCP Stdio Akış Sanitizasyonu ve JSON-RPC Protokol Bütünlüğü:** `aegis_install_plugin` ve CLI modüllerinde (`plugin-management-commands.ts`, `package-manager-installer.ts`) tüm bilgilendirme logları MCP oturumlarında doğrudan `stderr` (`logOutput`) kanalına yönlendirilir; `process.stdout` akışı %100 saf ve kesintisiz JSON-RPC 2.0 mesajlarına ayrılarak Antigravity ve Claude istemcilerinin ayrıştırma (parse) hatalarıyla çökmesi önlenir.
- **Dinamik Eklenti Yaşam Döngüsü & Event Bus Bellek Koruması:** `PluginRegistry` içinde her eklenti için `eventUnsubscribers: Map<string, () => void>` tutulur; eklenti kaldırıldığında (`unregisterPlugin`) veya hot-reload sırasında yenilendiğinde (`replacePlugins`) eski olay dinleyicileri otomatik olarak abonelikten çıkarılır (unsubscribe). Böylece zombi listener'lar ve bellek sızıntıları engellenir; dinamik JS/TS eklentilerinde `onInit` ve `onEvent` yaşam döngüsü kancaları deterministik olarak koşturulur.
- **Çekirdek Yaşam Döngüsü Olay Veriyolu Yayımı:** Tanımlı `AegisEventType` olayları çekirdek komutlarına entegre edilmiştir. `task:claimed` ve `task:released` TIP görev döngülerinde (`task-commands.ts`), `cage:check:passed` ve `cage:check:failed` ise Demir Kafes kalite kapısında (`cage-check-runner.ts`) tip-güvenli yüklerle yayımlanır; `AegisEventBus.publish` wildcard ve spesifik dinleyicileri `Set` ile tekilleştirerek çifte çağrıları engeller.
- **Çoklu Worktree Kök Dizin Mutex Çözümlemesi (`findRepoRoot`) & Fail-Closed Kilit Politikası:** `experimental/solver` ve `experimental/qa` gibi paralel Git worktree'lerinde çalışırken `findRepoRoot` yardımıyla ana depo kökü tespit edilir ve `.aegis/package-manager.lock` mutex'i merkezi olarak koordine edilir. Mutex edinimi zaman aşımına uğradığında işlem sessizce yutulmak yerine `executeWithLock` üzerinden fail-closed katı ret ile durdurulur.
- **Subprocess MCP Hata İletimi, stdin EPIPE Koruması & Windows Süreç Ağacı İmhası:** `SubprocessMcpPluginAdapter` alt süreçten dönen `parsed.error` yanıtlarını tespit ederek bekleyen istekleri açık JSON-RPC hatasıyla reddeder; kırık boru (`EPIPE`) durumlarına karşı `childProcess.stdin.write` güvenli blok içine alınmıştır; Windows ortamında `onDestroy()` tetiklendiğinde `taskkill /pid <PID> /T /F` çalıştırılarak tüm alt süreç ağacı (Python/Node/kabuk) arkada zombi süreç bırakmadan kökten imha edilir.
- **Monorepo Lockfile Bütünlüğü:** `packages/core/plugin-api` bağımlılıkları `package-lock.json` ile senkronize edilerek Turborepo transitive closure uyarıları ve lockfile drift riskleri tamamen giderilmiştir.

---

### 9. Substrat Açıkları, Mimari Bütünlük & Performans Optimizasyonu (RFC-042)
- **Paket Yöneticisi ve Yol Enjeksiyon Kalkanı (`isValidPackageName` & Kök Dizin Sınırı):** `PackageManagerInstaller.installPluginPackage` ve `uninstallPluginPackage` çağrılarında katı regex kontrolü ile bayrak enjeksiyonları (`--scripts-prepend-node-path`, `--upload-pack`) ve sahte protokol şemaları (`http:`, `file:`) tamamen engellenir. `PluginModuleLoader` dosya yükleme rotalarında `path.resolve` ve `path.relative` hiyerarşisiyle proje çalışma alanı dışına sızan (Path Traversal) izinsiz modül çağrıları engellenir.
- **Alt Süreç Ortam Değişkeni İzolasyonu & Olay Yükü Değiştirilemezliği:** `SubprocessMcpPluginAdapter` alt süreçlere ev sahibi makinenin `GITHUB_TOKEN`, `AWS_SECRET_ACCESS_KEY` gibi gizli kimlik bilgilerini sızdırmaz; yalnızca izinli sistem değişkenlerini (`PATH`, `SYSTEMROOT`, `LANG`, vb.) filtreler. `AegisEventBus.publish` ile dağıtılan olay yükleri `Object.freeze` ile dondurularak aboneler arasında veri manipülasyonu (tampering) imkansız kılınır.
- **Yapılandırılmış Hata Yayımı & ESM Önbellek Zehirlenmesi Koruması:** `PluginRegistry.dispatchWithTimeout` harici eklentinin fırlattığı istisnaları sessizce `undefined` döndürmek yerine JSON-RPC uyumlu yapılandırılmış hata nesnesi (`{ error: ... }`) olarak yayar. `PluginModuleLoader` ESM modüllerini belleğe alırken `?t=${Date.now()}` zaman damgası önbellek kırıcısı ekleyerek diskteki değişikliklerin anında canlıya geçmesini sağlar; eklenti silinirken kanonik ID taranarak bellekten güvenle unregister edilir.
- **O(1) Ters Takım İndeksleme & Paralel Event Bus:** `PluginRegistry` içinde tutulan `toolToPluginMap` ters dizini sayesinde MCP araç çağrıları $O(N \cdot M)$ tarama yerine $O(1)$ sabit zaman karmaşıklığında doğrudan ilgili eklentiye yönlendirilir. `AegisEventBus` aboneleri seri döngüde bloke etmek yerine `Promise.allSettled` ve her abone için 1,500ms bağımsız zaman aşımı korumasıyla paralel olarak koşturur.
- **Alt Süreç Otomatik İyileştirme & `aegis_uninstall_plugin` Çekirdek Aracı:** Çöken stdio alt süreçleri talep üzerine (on-demand) otomatik olarak yeniden ayağa kaldırılır (`spawnAndDiscover`), alt süreçlerden gelen JSON-RPC bildirimleri `mcp:notification` olayı olarak Event Bus'a yönlendirilir, paket yöneticisi işlemleri 45 saniyelik asılı kalma kalkanıyla güvenceye alınır ve otonom ajanların çalışma zamanında eklenti kaldırabilmesi için `aegis_uninstall_plugin` yetkili aracı sisteme kazandırılmıştır.
- **Mimari Ayrıştırma (Decoupling):** `McpDynamicRegistry` içerisindeki Godot dosya kontrolleri `CapabilityCatalog` marker soyutlaması (`resolveBuiltinPlugins`) altına alınarak çoklu ekosistem motor bağımsızlığı pekiştirilmiştir.
