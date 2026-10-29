# Aegis Mimari Karar Kayıtları & RFC Dizini (RFC-001 - RFC-047)

## Living Memory (Three Bullets)
• Aegis Çekirdek Motorunun Onaylanmış 47 Mimari Tasarım Belgesi (RFC-001 - RFC-047).
• 8 Temel Mimari Spesifikasyon Alanı Altında Yapılandırılmış Kanonik Karar Kayıtları.
• Demir Kafes Standartları ve Kabul Kriterleriyle Doğrulanmış Üretim Spesifikasyonları.

## 🏛️ Aegis Mimari Karar Kayıtları & RFC Dizini (RFC-001 - RFC-045)

Aegis ekosistemindeki tüm mimari evrimler ve köklü yapısal kararlar, **RFC (Request for Comments)** protokolü üzerinden tasarlanır, tartışılır, kabul kriterlerine bölünür ve yaşayan GitHub Wiki spesifikasyonlarına dönüştürülür.

Dağınık ve okunaksız onlarca alt sayfa yerine, 45 onaylı RFC belgesi **8 Temel Mimari Spesifikasyon** altında toplanmış ve her bir karar ilgili alan dokümantasyonuna bağlanmıştır.

---

### 📚 8 Temel Alana Göre Yapılandırılmış RFC Kararları

#### 1. Kod Tabanı Hafızası & AST Zekâsı ([[Spec-Memory-and-AST]])
| RFC No | Başlık ve Mimari Kapsam | Durum | Spesifikasyon Bağlantısı |
|---|---|---|---|
| **RFC-003** | **Lightweight Incremental Symbol Index & Evidence-Based Triage:** AST sembol indeksi ve sahte bug önleyici triyaj kapısı. | `Accepted / Implemented` | [[Spec-Memory-and-AST]] |
| **RFC-004** | **Relational Knowledge Graph & Cross-Reference Engine:** Çağrı ilişkileri, sinyal ve sahne bağlantı çizgesi. | `Accepted / Implemented` | [[Spec-Memory-and-AST]] |
| **RFC-006** | **Integration of ast-grep, RTK Token Killer & Context7:** Yapısal AST arama, log sıkıştırma ve resmi kütüphane dokümantasyonu. | `Accepted / Implemented` | [[Spec-Memory-and-AST]] |
| **RFC-007** | **Fortified 5-Layer Codebase Memory IDE Integration:** 5 katmanlı hafıza mimarisinin editörlere entegrasyonu. | `Accepted / Implemented` | [[Spec-Memory-and-AST]] |
| **RFC-008** | **Comprehensive 5-Layer Memory IDE Gap Remediation:** Hafıza motorundaki uç durumların giderilmesi. | `Accepted / Implemented` | [[Spec-Memory-and-AST]] |
| **RFC-010** | **Deterministic Context Memory Auto-Sync & Cold Start:** Otomatik hafıza eşitleme ve soğuk başlangıç indeksleyici. | `Accepted / Implemented` | [[Spec-Memory-and-AST]] |
| **RFC-016** | **Symbiotic Substrate 2.0 & Contract Drift Radar:** Bounded Transitive Type Closure ve lockfile hash radarı. | `Accepted / Implemented` | [[Spec-Memory-and-AST]] |
| **RFC-031** | **CLI Test Suite Acceleration & Scoped Memory Cold Start:** Süreç üretiminin elenmesi ve hafıza soğuk başlangıcı. | `Accepted / Implemented` | [[Spec-Memory-and-AST]] |

#### 2. Godot Substrate 3.0 & Motor Köprüsü ([[Spec-Godot-Substrate]])
| RFC No | Başlık ve Mimari Kapsam | Durum | Spesifikasyon Bağlantısı |
|---|---|---|---|
| **RFC-002** | **Aegis Godot Bridge:** Godot 4 canlı RPC, ClassDB Oracle, BoundingBox UI ve doctool entegrasyonu. | `Accepted / Implemented` | [[Spec-Godot-Substrate]] |
| **RFC-035** | **Godot Substrate 3.0 Quality Gates & Full Lifecycle Engine Harness:** Çift yönlü WebSocket köprüsü, port yönlendirme, derleyici ön-kontrolü ve 27 MCP aracı. | `Accepted / Implemented` | [[Spec-Godot-Substrate]] |
| **RFC-046** | **Autonomous Godot Substrate 3.0 Resilience, WebSocket RFC 6455 Heartbeat Protocol, Socratic Session Persistence & Realtime Telemetry Hardening:** WebSocket RFC 6455 Ping/Pong kontrol çerçevesi yankısı, anında RPC kopma drenajı (`drainPendingCommands`), Windows `process.kill` sinyal düzeltmesi, playtest `SCRIPT ERROR` & yetim düğüm dedektörü, proaktif worktree `.gdignore` kalkanı, Sokratik teşhis disk kalıcılığı (`.aegis/sessions/`), kesintisiz `--session` sürdürme ve Dashboard SSE keepalive kalp atışı. | `Accepted / Implemented` | [[Spec-Godot-Substrate]] / [[Spec-Diagnostic-and-Dialogue]] |
| **RFC-050** | **Aegis Hake-Engine Forensic Hardening: Facade Contract Parity, Godot 4.x UID Sync, Headless Parse Order & Tree-Kill Watchdog:** Monolit parçalamalarında sözleşme/kamu arayüzü parite kalkanı (`ContractParityVerifier`), Godot 4 ResourceUID motoru ve sahne `ext_resource` bağlayıcı (`GodotUidSynchronizer`), Windows `taskkill /F /PID /T` süreç ağacı katili (`ProcessTreeKiller`) & `SCRIPT ERROR` fail gate, headless explicit preload denetimi (`GD_010`), proaktif worktree `.gdignore` kalkanı ve büyük pişmiş veri (`data/baked/*`, `content_pack.json`) diff muafiyeti. | `Accepted / Implemented` | [[Spec-Godot-Substrate]] / [[Spec-Quality-and-Iron-Cage]] |
| **RFC-051** | **Aegis Scene Semantic Merge, Autoload DAG, Signal Arity & Visual Substrate:** AST-farkında TSCN/TRES 3-yönlü anlamsal merge sürücüsü (`GodotSceneReconciler`), Autoload bağımlılık grafiği & topolojik sıralayıcı (`AutoloadDagResolver`), sinyal parametre arity ve imza uyumluluğu (`GD_011_SIGNAL_ARITY_MISMATCH`), döngüsel sahne preload dedektörü (`CyclicSceneDetector`), poliglot C# Godot nitelik ayrıştırıcısı, sahipsiz UID temizleyicisi (`GodotUidSweeper`) ve dinamik yetim düğüm bellek bekçisi (`GodotOrphanMonitor`). | `Proposed / Active Discussion` | [[Spec-Godot-Substrate]] / [[Spec-Quality-and-Iron-Cage]] |

#### 3. Deterministik Demir Kafes & Kalite Kapıları ([[Spec-Quality-and-Iron-Cage]])
| RFC No | Başlık ve Mimari Kapsam | Durum | Spesifikasyon Bağlantısı |
|---|---|---|---|
| **RFC-005** | **Language-Specific Clean Architecture Guardrails:** TypeScript ve GDScript için anti-spagetti kuralları. | `Accepted / Implemented` | [[Spec-Quality-and-Iron-Cage]] |
| **RFC-009** | **Deep Logic Defects Remediation & Autonomous Execution:** Otonom motorun mantıksal kusurlardan arındırılması. | `Accepted / Implemented` | [[Spec-Quality-and-Iron-Cage]] |
| **RFC-011** | **Enterprise .NET C# Toolchain:** Windows Desktop ve Linux Native C# orkestrasyonu. | `Accepted / Implemented` | [[Spec-Quality-and-Iron-Cage]] |
| **RFC-012** | **Demir Kafes Autonomous Architectural Decomposition:** 300 satır/dosya, 40 satır/fonksiyon anayasal kapısı. | `Accepted / Implemented` | [[Spec-Quality-and-Iron-Cage]] |
| **RFC-024** | **Next-Gen Evidence-Based Bug Triage Engine:** Çok çekirdekli paralellik, artımlı önbellek ve sıfır sahte alarm. | `Accepted / Implemented` | [[Spec-Quality-and-Iron-Cage]] |
| **RFC-032** | **Deterministic Incremental Caching for Demir Kafes (Fast-Stat Radar):** mtime radarıyla anlık cage denetimi. | `Accepted / Implemented` | [[Spec-Quality-and-Iron-Cage]] |
| **RFC-047** | **Autonomous Core Security Boundaries, MCP RBAC Shield, Watchdog Precision & Polyglot AST Hardening:** MCP RBAC ve yol sınırlandırması, watchdog reclaimer @ önek toleransı, stdio drenajı, AST grep döngü kalkanı, poliglot test tahrif radarı ve sıfır taban çizgili runaway diff. | `Accepted / Implemented` | [[Spec-Quality-and-Iron-Cage]] / [[Spec-Toolchain-and-Performance]] |
| **RFC-047** | **Autonomous Core Security Boundaries, MCP RBAC Shield, Watchdog Reclaimer Precision & Polyglot AST Engine Hardening:** Poliglot test tahrif koruması (C#, Go), boşluk-bağımsız sahte assertion radarı, sıfır-tabanlı runaway diff denetimi, kanonik MCP yetki sınırlandırması (`path.relative`), sahte sahipsiz görev gasbının önlenmesi ve AST sıfır-uzunluk döngü kalkanı. | `Accepted / Implemented` | [[Spec-Quality-and-Iron-Cage]] / [[Spec-Toolchain-and-Performance]] |

#### 4. Git Worktree İzolasyonu, Kilitler & TIP ([[Spec-Worktree-and-TIP]])
| RFC No | Başlık ve Mimari Kapsam | Durum | Spesifikasyon Bağlantısı |
|---|---|---|---|
| **RFC-013** | **Autonomous Resilient Branch Reconciliation & Master Merge:** Çok kademeli atomik birleştirme boru hattı. | `Accepted / Implemented` | [[Spec-Worktree-and-TIP]] |
| **RFC-019** | **Speculative Multi-Agent Execution & Tournament Verification:** Paralel hipotez yürütme ve turnuva doğrulama. | `Accepted / Implemented` | [[Spec-Worktree-and-TIP]] |
| **RFC-026** | **Cold-Start Indexer Worktree Isolation:** Worktree dizin izolasyonu ile gereksiz AST yürüyüşlerinin elenmesi. | `Accepted / Implemented` | [[Spec-Worktree-and-TIP]] |
| **RFC-034** | **Google Antigravity Bidirectional Orchestration & TIP Bridge:** Evrensel CLI (aegis), TIP protokolü ve MCP köprüsü. | `Accepted / Implemented` | [[Spec-Worktree-and-TIP]] |
| **RFC-044** | **Autonomous TIP Multi-Agent Concurrency, File Mutex Race Conditions & Cross-Worktree Deadlock Elimination:** Kök dizin sabitlemesi, atomik dosya yazımı, dinamik rol çözümü, asenkron acquireAsync, 5s heartbeat radarı, hassas stash guard ve otonom lock:reclaim MCP aracı. | `Accepted / Implemented` | [[Spec-Worktree-and-TIP]] |
| **RFC-045** | **Autonomous Multi-Agent Consensus, Dynamic Worktree Rebase/Sync, and Distributed File Mutex Precision Hardening:** Worktree kök dizin sabitlemesi, PID-zenginleştirilmiş kilitler, otonom deadlock kurtarma, zombi rebase imhası, withMergeLock çapraz süreç muteksi, preMergeSha cerrahi geri alma ve merkezi hafıza deposu. | `Accepted / Implemented` | [[Spec-Worktree-and-TIP]] |

#### 5. Sokratik Teşhis, Diyalog & Devre Kesici ([[Spec-Diagnostic-and-Dialogue]])
| RFC No | Başlık ve Mimari Kapsam | Durum | Spesifikasyon Bağlantısı |
|---|---|---|---|
| **RFC-014** | **Socratic Evidence-Based Diagnostic Dialogue Engine:** 3 turlu Sokratik hipotez ve kanıt tabanlı hata ayıklayıcı. | `Accepted / Implemented` | [[Spec-Diagnostic-and-Dialogue]] |
| **RFC-015** | **Socratic Interactive Debugging & Antigravity Harmony:** Antigravity ile derin uyumlu etkileşimli hata teşhisi. | `Accepted / Implemented` | [[Spec-Diagnostic-and-Dialogue]] |
| **RFC-046** | **Socratic Diagnostic Dialogue Session Disk Persistence & Resume:** Sokratik oturumların `.aegis/sessions/` disk kalıcılığı, atomik yazımı ve CLI `--session` ile kesintisiz sürdürülmesi. | `Accepted / Implemented` | [[Spec-Diagnostic-and-Dialogue]] |

#### 6. Google NotebookLM & Yaşayan Bilgi Döngüsü ([[Spec-NotebookLM-and-Knowledge]])
| RFC No | Başlık ve Mimari Kapsam | Durum | Spesifikasyon Bağlantısı |
|---|---|---|---|
| **RFC-001** | **Autonomous NotebookLM Ideation & Gap-Filling Engine:** Doğrulanmış mimari zemin araştırması ve Wiki sentezi. | `Accepted / Implemented` | [[Spec-NotebookLM-and-Knowledge]] |
| **RFC-017** | **Zero-Chromium NotebookLM Bridge:** Bağımsız HTTP/JSON tabanlı sıfır-chromium istemci entegrasyonu. | `Accepted / Implemented` | [[Spec-NotebookLM-and-Knowledge]] |
| **RFC-018** | **Autonomous Deep Research Loop & Freshness Pruning:** Otonom derin araştırma ve bilgi tazeliği döngüsü. | `Accepted / Implemented` | [[Spec-NotebookLM-and-Knowledge]] |
| **RFC-020** | **Interactive Auth Resolution Tri-State Protocol:** Kesintisiz modal yetkilendirme ve rızaya dayalı düşüş. | `Accepted / Implemented` | [[Spec-NotebookLM-and-Knowledge]] |
| **RFC-021** | **Universal Chromium Browser Bridge & Interactive CDP Substrate:** Tarayıcı tespiti ve uzaktan CDP köprüsü. | `Accepted / Implemented` | [[Spec-NotebookLM-and-Knowledge]] |
| **RFC-022** | **Ambient Harvester & Conversational Account Switch:** Sıfır-tıklama ortam tarayıcısı ve DPAPI çerez kasası. | `Accepted / Implemented` | [[Spec-NotebookLM-and-Knowledge]] |
| **RFC-023** | **Autonomous Knowledge Lifecycle Management & Quota Sentinel:** 50-kaynak tavanı koruması ve Mezar Taşı Mahzeni. | `Accepted / Implemented` | [[Spec-NotebookLM-and-Knowledge]] |

#### 7. Araç Zinciri, Monorepo Hızlandırma & Watchdog ([[Spec-Toolchain-and-Performance]])
| RFC No | Başlık ve Mimari Kapsam | Durum | Spesifikasyon Bağlantısı |
|---|---|---|---|
| **RFC-025** | **Turborepo Acceleration & Content-Addressed Caching:** Git hookları için Turborepo önbelleği. | `Accepted / Implemented` | [[Spec-Toolchain-and-Performance]] |
| **RFC-027** | **Web Dashboard Test Performance & Process Spawn Optimization:** Test paketinde gereksiz süreç üretiminin engellenmesi. | `Accepted / Implemented` | [[Spec-Toolchain-and-Performance]] |
| **RFC-028** | **High-Performance Windows Process Termination:** Görev ağaçlarının taskkill /T /F ile sızdırmaz biçimde kapatılması. | `Accepted / Implemented` | [[Spec-Toolchain-and-Performance]] |
| **RFC-029** | **Zero-Roundtrip GitHub Wiki Synchronization:** Sıfır ağ gecikmeli yerel git radarı ve iki yönlü senkronizasyon. | `Accepted / Implemented` | [[Spec-Toolchain-and-Performance]] |
| **RFC-030** | **Deterministic Zero-Latency Offline Git Substrate:** Soket zaman aşımı koruması ve çevrimdışı çalışma. | `Accepted / Implemented` | [[Spec-Toolchain-and-Performance]] |
| **RFC-033** | **Monorepo TypeScript Project References & Incremental Build:** composite: true ile derleme süresinin %80 kısaltılması. | `Accepted / Implemented` | [[Spec-Toolchain-and-Performance]] |
| **RFC-047** | **Watchdog Precision Reclaimer, Heartbeat Stdio Drain & AST Loop Guard:** `@issue-solver` kilit eşleştirme hassasiyeti, 500ms stdio drenajı ve regex lastIndex ilerletme muhafazası. | `Accepted / Implemented` | [[Spec-Toolchain-and-Performance]] |
| **RFC-048** | **Autonomous GitHub Live Substrate, Wiki Branch Agility, Polyglot Mutation Gate & Orchestrator Hardening:** GitHub Live ikincil rate-limit ve sayfalama direnci, dinamik Wiki dal çözümleme (`resolveDefaultBranch`), çok dilli (`==`, `!=`, Python `True`/`False`, `and`/`or`) mutasyon motoru ve dedüplikasyonu, `IdeLauncher` kabuk enjeksiyon kalkanı ve `LockPersistence` modüler kilit depolama mimarisi. | `Accepted / Implemented` | [[Spec-Toolchain-and-Performance]] |
| **RFC-049** | **Autonomous Architectural Facade Decomposition, Direct Issue Retrieval & SSE Resilience:** O(1) doğrudan GitHub issue erişimi (`getIssue`), `GitHubHttpClient` taşıma katmanı, `DialogueSessionStore` diyalog disk kalıcılığı, `SseBroadcastHub` SSE istemci ve heartbeat yöneticisi, `command-registry.ts` CLI komut haritası ayrıştırması ve AST `structuredClone` sembol klonlama optimizasyonu. | `Accepted / Implemented` | [[Spec-Toolchain-and-Performance]] |

#### 8. Eklenti Ekosistemi & Dinamik Yükleyici ([[Spec-Plugin-Ecosystem]])
| RFC No | Başlık ve Mimari Kapsam | Durum | Spesifikasyon Bağlantısı |
|---|---|---|---|
| **RFC-036** | **Decoupled Plugin Architecture & External Repository Substrate:** Çekirdek motor ve araç setlerinin ayrıştırılması, bağımsız repo yapısı ve ekosistem ayak izi minimizasyonu. | `Accepted / Implemented` | [[Spec-Plugin-Ecosystem]] |
| **RFC-037** | **Dynamic Plugin Architecture, JIT Activation, and Declarative MCP Tool Discovery:** `@aegis/plugin-api`, `PluginRegistry`, MCP Schema Gate, JIT ekosistem tespiti ve CLI plugin yönetimi. | `Accepted / Implemented` | [[Spec-Plugin-Ecosystem]] |
| **RFC-038** | **Dynamic External Plugin Runtime Loading, Scaffolding Generator, and Custom Quality Gate Substrate:** Dual-path ESM/CJS runtime loader, Duck-typing sözleşme doğrulaması, `aegis plugin create` şablonlayıcı, çoklu eklenti kalite kapısı birleştirme (`QualityGateAggregator`), debounced canlı hot-reload ve Circuit Breaker zaman aşımı koruması. | `Accepted / Implemented` | [[Spec-Plugin-Ecosystem]] |
| **RFC-039** | **Next-Gen Plugin Substrate: Package Manager Auto-Install, Polyglot Stdio MCP Bridge, Capability Catalog & Event Bus:** Otomatik paket yöneticisi radarı (`PackageManagerInstaller`), evrensel stdio MCP alt-süreç köprüsü (`SubprocessMcpPluginAdapter`), token-tasarruflu otonom yapay zeka yetenek kataloğu (`CapabilityCatalog`), eklentiler arası olay veriyolu (`AegisEventBus`) ve konfigürasyon şema sözleşmeleri. | `Accepted / Implemented` | [[Spec-Plugin-Ecosystem]] |
| **RFC-040** | **Autonomous Plugin Hardening: Dynamic MCP Tools Protocol, JIT Actuation, Subprocess Resilience & Multi-Worktree Mutex:** MCP `notifications/tools/list_changed` protokolü, otonom AI `aegis_install_plugin` JIT kurulum aracı, `SubprocessTerminatedError` & stderr tamponu, canlı yeniden yüklemede zombi süreç imhası (`replacePlugins`), çoklu worktree paket yöneticisi mutex'i (`WorktreeMutex`) ve `failClosed` kalite kapısı politikası. | `Accepted / Implemented` | [[Spec-Plugin-Ecosystem]] |
| **RFC-041** | **Autonomous Plugin Substrate Defect Remediation & Production Hardening:** MCP Stdio akış sanitizasyonu, Dinamik eklenti yaşam döngüsü & event bus bellek koruması, çekirdek olay veriyolu yayımı (`task:claimed/released`, `cage:check:passed/failed`), çoklu worktree kök dizin mutex çözümlemesi (`findRepoRoot`) & fail-closed kilit politikası, Subprocess MCP hata iletimi & Windows süreç ağacı imhası (`taskkill /T /F`) ve lockfile bütünlük senkronizasyonu. | `Accepted / Implemented` | [[Spec-Plugin-Ecosystem]] |
| **RFC-042** | **Autonomous Plugin Substrate Vulnerability, Architectural Integrity & Performance Optimization:** Paket yöneticisi ve modül yükleyici enjeksiyon kalkanı, alt süreç gizli ortam değişkeni sanitizasyonu, değiştirilemez dondurulmuş olay yükleri, yapılandırılmış hata yayımı, ESM dinamik import önbellek kırıcı (`?t=timestamp`), kanonik ID unregister temizliği, O(1) ters takım indeksleme (`toolToPluginMap`), paralel non-blocking olay veriyolu, alt süreç otomatik iyileştirme, `aegis_uninstall_plugin` çekirdek MCP aracı ve Godot marker soyutlaması. | `Accepted / Implemented` | [[Spec-Plugin-Ecosystem]] |

_Published to Aegis Living Memory on: 2026-10-29T20:00:00.000Z_
