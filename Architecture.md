# Aegis Kapsamlı Mimari Rehberi & Otonom Koşum Düzeni

## Living Memory (Three Bullets)
• Git Worktree fiziksel izolasyonu, 14-paket modüler monorepo ve TIP çekme tabanlı görev protokolü.
• 27-araçlık birleşik yerel MCP ekosistemi, 5-katmanlı kod hafızası ve Godot Substrate 3.0 motor köprüsü.
• Deterministik Demir Kafes (300/40), Sokratik teşhis, %70 mutasyon test kapısı ve 4 adımlı atomik merge pipeline.

## 🏛️ Aegis Çekirdek Sistem Mimarisi & Otonom Koşum

Aegis, modern yapay zekâ destekli kodlamayı ("vibe coding") rastgele ve kontrolsüz LLM halüsinasyonlarından arındırıp; deterministik, cerrahi ve kurumsal düzeyde bir otonom yazılım mühendisliği motoruna dönüştürür. Çok katmanlı mimarisi sayesinde birden fazla bağımsız ajan, tek bir repoda çakışmasız ve eş zamanlı çalışabilir.

```mermaid
flowchart TD
  subgraph IDE["IDE & Agent İstemcileri"]
    AG["Google Antigravity / Mulgravity"]
    CR["Cursor AI / Windsurf / Zed"]
    VS["VS Code / Claude Code"]
    WB["Web Dashboard (SSE :3000)"]
  end

  subgraph Substrate["Evrensel CLI & TIP Katmanı"]
    UCLI["Universal aegis Binary (Her Dizin)"]
    TIP["Task Ingestion Protocol (.aegis/task-inbox.json)"]
    LOCK["Atomik Dosya Kilitleri (.aegis/locks.json)"]
  end

  subgraph MCP["Aegis Birleşik MCP Sunucusu (:stdio)"]
    M1["27 Yetkili MCP Aracı (Hafıza, AST, Görevler, Godot)"]
  end

  subgraph Worktrees["Fiziksel Git Worktree Alanları"]
    WTS["experimental/solver (aegis/solver)"]
    WTQ["experimental/qa (aegis/qa)"]
    WTD["experimental/docs (aegis/docs)"]
    WTU["experimental/ui (aegis/ui)"]
  end

  subgraph Gates["Demir Kafes & Çoklu Kalite Kapıları"]
    CAGE["Deterministik Demir Kafes (Fast-Stat Radar)"]
    SOC["Sokratik Teşhis Kapısı (aegis debug)"]
    MM["Multimodal Kapı: Demir Kafes + Playtest"]
    MUT["%70 Mutasyon Test Kapısı"]
    ORACLE["Immutable Oracle (Test Tahrif Kalkanı)"]
  end

  IDE --> Substrate
  IDE --> MCP
  Substrate --> TIP
  TIP --> Worktrees
  Worktrees --> Gates
  Gates --> Merge["4 Adımlı Atomik Merge Pipeline"]
  Merge --> Master["Canlı Master & GitHub Wiki Yaşayan Bellek"]
```

---

### 1. 14-Paket Modüler Monorepo & TypeScript Project References
Aegis, bağımsız mikro-çekirdek felsefesiyle Turborepo ve TypeScript Project References (`tsconfig.json`) altyapısında 14 pakete bölünmüştür:

| Paket | Görev & Sorumluluk |
|---|---|
| `@aegis/core/ast-skeleton` | 5-Katmanlı hafıza, çok dilli AST iskeletleme (TS/PY/GD/RS/Go/C#), Symbiotic Substrate 2.0 ve sembol indeksi. |
| `@aegis/core/compound-checker` | Kaskad hata tespiti ve ardışık regresyon önleyici devre kesici. |
| `@aegis/core/github-live` | GitHub REST/GraphQL entegrasyonu, Context7 köprüsü, Projects v2, RFC triyajı, Wiki senkronizasyonu ve NotebookLM. |
| `@aegis/core/iron-cage` | Deterministik Demir Kafes (300/40), Fast-Stat Cache Radar ve kanıt tabanlı triyaj kapısı. |
| `@aegis/core/mcp-security` | Rol tabanlı MCP RBAC ve hız sınırlama güvenlik katmanı. |
| `@aegis/core/orchestrator` | Git worktree orkestrasyonu, muteks kilitler, görev dağıtıcısı ve 4 adımlı atomik merge pipeline. |
| `@aegis/core/trust-verifier` | Immutable Oracle (test tahrifat tespiti) ve test güvenilirlik denetçisi. |
| `@aegis/core/watchdog` | 3-fazlı adaptif zaman aşımı, devre kesici (Circuit Breaker) ve RTK Token Killer. |
| `@aegis/plugins/godot-bridge` | Godot 4.x Substrate 3.0, ClassDB Oracle, WebSocket RPC köprüsü, derleyici ön-kontrolü ve playtesting. |
| `@aegis/plugins/telemetry-tester` | Sıfır-token BoundingBox responsive layout inspector ve mutasyon testi kapısı. |
| `@aegis/dialogue-engine` | 3-fazlı Sokratik etkileşimli teşhis, semptom sınıflandırıcı ve hipotez üretici. |
| `@aegis/web-dashboard` | SSE destekli gerçek zamanlı komuta merkezi web paneli (`localhost:3000`). |
| `@aegis/shared` | Paketler arası paylaşılan TypeScript tipleri ve IDE sözleşmeleri. |
| `@aegis/cli` | Evrensel `aegis` CLI komut seti ve yerel stdio JSON-RPC MCP sunucusu (`aegis mcp`). |

---

### 2. 5-Katmanlı Kod Tabanı Hafızası & Cerrahi AST İskeletleme
LLM'lerin devasa dosyaları okuyarak bağlam penceresini şişirmesini ve halüsinasyon görmesini engellemek için 5 katmanlı cerrahi hafıza devrededir:
1. **Katman 1 - Çok Dilli AST İskeletleme:** TS, Python, GDScript, Rust, Go ve C# dosyalarındaki fonksiyon gövdelerini gizleyip yalnızca tip ve sözleşme iskeletini çıkarır (%70-95 token tasarrufu).
2. **Katman 2 - Symbiotic Substrate 2.0:** Sözleşme kayması radarı (`aegis deps:drift`) ile lockfile ve dış bağımlılık driftlerini anında tespit eder.
3. **Katman 3 - İlişkisel Graf Motoru:** Sembolün çağıranlarını, çağırdıklarını, bağlı Godot sinyallerini ve sahnelerini haritalandırır (`find_symbol`, `trace_relational`).
4. **Katman 4 - Context7 Zemin Doğrulaması:** Godot 4.x, TypeScript, .NET gibi resmi kütüphanelerin doğrulanmış API dokümantasyonunu enjekte eder (`context7_query`).
5. **Katman 5 - Canlı Artımlı İzleyici:** `aegis memory:watch` ile dosya sistemindeki değişiklikleri yakalayarak AST önbelleğini anında günceller.

---

### 3. Fiziksel Git Worktree İzolasyonu & TIP Protokolü
Ajanların ana depoda doğrudan commit atması veya birbirinin kodunu ezmesi kesin olarak yasaktır:
- **İzole Worktree Dizinleri:** `experimental/solver` (`aegis/solver`), `experimental/qa` (`aegis/qa`), `experimental/docs` (`aegis/docs`), `experimental/ui` (`aegis/ui`), `experimental/contributor`.
- **Zorunlu Ajan Rozetleri:** Her ajan yanıtının başında kimliğini ilan eder (`[ISSUE SOLVER]`, `[QA HUNTER]`, `[DOC ARCHITECT]`, `[UI SPECIALIST]`).
- **Çekme Tabanlı TIP (Task Ingestion Protocol):**
  - Görev `aegis task:inject <id> [agent]` ile `.aegis/task-inbox.json` içine hazırlanır.
  - Ajan `aegis task:pull [role]` veya `task_inbox_pull` ile görevini çeker.
  - `.aegis/locks.json` üzerinden hedef dosyalara kalıcı muteks kilidi konur (`task_claim`).
  - İş bittiğinde `task_release` ile kilitler çözülür.

---

### 4. 27-Araçlık Birleşik MCP Ekosistemi & Evrensel CLI
Aegis, harici 196+ dağınık ve şişirilmiş araç yerine tam yetkili, güvenli ve deterministik 27 araçlık yerel MCP sunucusu sunar:
- **Hafıza & Gezinme (4):** `memory_query`, `memory_stats`, `find_symbol`, `trace_relational`.
- **AST & Satır Bütçesi (4):** `ast_search`, `ast_replace`, `skeleton_extract`, `budget_inspect`.
- **Kalite & Teşhis (5):** `cage_check`, `triage`, `socratic_diagnose`, `context7_query`, `rtk_compress`.
- **TIP & Kilit Yönetimi (6):** `task_inbox_pull`, `task_claim`, `task_release`, `task_list`, `lock_status`, `worktree_status`.
- **Godot Substrate 3.0 (8):** `aegis_godot_status`, `aegis_godot_validate`, `aegis_godot_playtest`, `aegis_godot_inspect_ui`, `aegis_godot_tree`, `aegis_godot_signals`, `aegis_godot_screenshot`, `aegis_godot_eval`.

---

### 5. Godot Substrate 3.0 & Çift Yönlü Motor Köprüsü

Aegis, Godot 4.7+ projelerinde kör dosya manipülasyonu yerine canlı çalışan oyun motoruyla tam entegre bir Substrate 3.0 köprüsü sunar:

```mermaid
flowchart LR
  subgraph AegisHost["Aegis CLI & MCP Host"]
    ROUTER["Deterministik Port Yönlendirici (6850-6853)"]
    PRE["Derleyici Ön-Kontrolü (--check-only ~200ms)"]
    WATCH["İşlem Ağacı Watchdog (Tree-Kill SIGKILL)"]
  end

  subgraph GodotEngine["Godot 4.7 Motor Çalışma Zamanı"]
    WS["Çift Yönlü WebSocket Köprüsü (:stdio / :ws)"]
    HANDSHAKE["Tek Seferlik Güvenli Token El Sıkışması"]
    RADAR["Yetim Düğüm Bellek Radarı (Orphan Delta)"]
    TELEMETRY["4-En-Boy Oranlı Duyarlı UI Denetimi"]
  end

  ROUTER <--> WS
  PRE --> GodotEngine
  WATCH --> GodotEngine
  HANDSHAKE --> WS
  GodotEngine --> RADAR
  GodotEngine --> TELEMETRY
```

- **Çift Yönlü WebSocket Köprüsü:** Canlı motor içi durum manipülasyonu, sahne ağacı (`aegis_godot_tree`), sinyal dinleme (`aegis_godot_signals`) ve dinamik eval (`aegis_godot_eval`).
- **Deterministik Port Yönlendirici:** Paralel worktree'lerin çakışmaması için her worktree'ye sabit port atanır (solver: `6850`, qa: `6851`, docs: `6852`, ui: `6853`).
- **Derleyici Ön-Kontrolü (`aegis_godot_validate`):** Sahne başlatmadan önce `--headless --check-only` ile 200ms altında sözdizimi ve tip hatalarını yakalar.
- **3-Kademeli Test Piramidi (GUT / GdUnit4):** Birim testler, entegrasyon testleri ve uçtan uca canlı oynanış testleri.
- **Yetim Düğüm Bellek Radarı:** Her playtest oturumunda `Performance.get_monitor(MONITOR_OBJECT_ORPHAN_NODE_COUNT)` ile sızıntıları algılar.
- **4-En-Boy Oranlı UI Telemetrisi (`aegis_godot_inspect_ui`):** 16:9, 16:10, 21:9 ve mobil dikey oranlarda sıfır-token BoundingBox taşma denetimi.

---

### 6. Deterministik Demir Kafes & Çoklu Kalite Kapıları

Aegis, LLM kod üretiminde regresyonu engellemek için anayasal kalite sınırları uygular:
1. **Demir Kafes Kuralları:**
   - Dosya başına maksimum **300 satır**.
   - Fonksiyon başına maksimum **40 satır**.
   - Yalnızca cerrahi birleşik diff (surgical unified diff) kabul edilir.
   - Commit öncesi test geçişi (%100) zorunludur.
2. **Fast-Stat Cache Radar:** Dosya satır sayılarını disk taraması yerine mtime hash önbelleğiyle 10ms altında denetler (`aegis cage:check`).
3. **%70 Mutasyon Test Kapısı (`aegis mutate <file>`):** Kod mantığındaki operatörleri mutasyona uğratarak test paketinin gerçek hata yakalama gücünü ölçer; %70 altında mutasyon puanı alan kodlar reddedilir.
4. **Immutable Oracle (`aegis audit <files>`):** Ajanın testleri gevşetmesini veya sahte geçiş (`assert true`) eklemesini önleyen kriptografik test tahrif koruması.
5. **Kanıt Tabanlı Bug Triyajı (`aegis triage`):** Sıfır yanlış alarm ile reprodüksiyon adımlarını doğrulamadan hata raporu açmaz.

---

### 7. Sokratik Hata Teşhisi & Akıllı Devre Kesici (Circuit Breaker)

Hatalarla karşılaşıldığında rastgele kod yamamak yasaktır. Aegis 3-fazlı Sokratik Teşhis uygular:
1. **Semptom Sınıflandırma (`aegis debug`):** Yığın izi ayrıştırılır, semantik hata kategorisi belirlenir (Tip Hatası, Bellek Sızıntısı, Yarış Durumu vb.).
2. **Hipotez Üretimi & Testi:** En olası 3 hipotez sıralanır ve en az kanıt gerektiren hipotez canlı çalışma zamanında sınanır.
3. **Klinik Reçete:** Sadece doğrulanmış hipotez için cerrahi diff reçetesi üretilir.
4. **Döngü Devre Kesici (`aegis loop:status` / `loop:reset`):** Bir ajan aynı hata üzerinde ardışık 3 kez başarısız olursa Circuit Breaker tetiklenir:
   - Görev derhal `blocked` durumuna çekilir.
   - Tüm muteks dosya kilitleri serbest bırakılır.
   - Ajan işlemci döngüsünü tüketmekten alıkonur ve hata insan geliştiriciye eskalasyon olarak iletilir.

---

### 8. Google NotebookLM Entegrasyonu & Yaşayan Bellek Yaşam Döngüsü

Aegis, büyük ölçekli bilgi tabanını Google NotebookLM ile canlı olarak senkronize eder:
- **Otonom Bilgi Grafı (AKG):** Kaynaklar otomatik olarak taranır, ilişkilendirilir ve özetlenir.
- **Mezar Taşı Mahzeni (Tombstone Vault):** Silinen veya budanan kaynaklar `.aegis/tombstones/` altında arşivlenir; veri kaybı yaşanmaz (`aegis nlm:prune`, `aegis nlm:restore`).
- **Ortam Oturumu Keşfi (Ambient Discovery):** Aktif CDP portları (9222–9229) ve Chromium çerez kasalarından oturum tokenları otomatik hasat edilir.
- **Üç Durumlu Doğrulama Protokolü (Tri-State Auth):** Oturum süresi dolduğunda ajan sessizce tahmin yürütmez; geliştiriciye net bir seçim sunar (Yenile, Çevrimdışı Devam Et, İptal Et).
- **Otomatik Wiki Senkronizasyonu (`aegis wiki:sync`):** RFC ve mimari değişiklikler anında GitHub Wiki remotesine senkronize edilir.

---

### 9. 4-Aşamalı Atomik Birleştirme Boru Hattı

Tamamlanan görevlerin ana dala aktarımı 4 aşamalı atomik hat üzerinden yürütülür:
1. **Aşama 1 - Multimodal Doğrulama:** Demir Kafes + Birim Testler + Mutasyon Kapısı + Playtest doğrulanır (`aegis verify:task`).
2. **Aşama 2 - Upstream Rebase:** Geliştirme dalı güncel `master` üzerine rebase edilir.
3. **Aşama 3 - Hızlı İleri / Atomik Birleştirme:** Fast-forward veya atomik merge commit ile master güncellenir; `.aegis/locks.json` kilitleri kaldırılır.
4. **Aşama 4 - Dinamik Kardeş Eşitleme (Sibling Sync):** Tüm paralel worktree'ler (`qa`, `docs`, `ui`) kullanıcı değişikliklerini korumak için stash korumalı olarak master ile eşitlenir.

_Published to Aegis Living Memory on: 2026-10-28T01:46:34.853Z_