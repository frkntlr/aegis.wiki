# Mimari Spesifikasyon: Godot Substrate 3.0 & Çift Yönlü Motor Köprüsü

## Living Memory (Three Bullets)
• Godot Substrate 3.0: Çift yönlü WebSocket köprüsü, deterministik port yönlendirme (6850..6853) ve RFC 6455 Ping/Pong heartbeat protokolü.
• Derleyici Ön-Kontrolü (--check-only ~200ms), SCRIPT ERROR denetimli Playtest Gate ve Yetim Düğüm Bellek Radarı.
• Kapsanan Kararlar: RFC-002 (Aegis Godot Bridge), RFC-035 (Godot Substrate 3.0 Quality Gates), RFC-046 (Godot Substrate Resilience & Heartbeat) ve RFC-050 (Godot UID Sync & Watchdog Substrate).

## 🎮 Mimari Spesifikasyon: Godot Substrate 3.0 & Motor Köprüsü

Aegis, modern oyun geliştirme projelerinde kör dosya manipülasyonu veya ezbere GDScript yazımı yerine canlı çalışan oyun motoruyla tam entegre bir Substrate 3.0 köprüsü sunar. Bu spesifikasyon; RFC-002 ve RFC-035 kararlarının sentezidir.

```mermaid
flowchart LR
  subgraph Host["Aegis CLI & MCP Host"]
    PORT["Deterministik Port Yönlendirici (6850-6853)"]
    PRE["Derleyici Ön-Kontrolü (--check-only ~200ms)"]
    DOG["İşlem Ağacı Watchdog (Tree-Kill SIGKILL)"]
  end
  subgraph Engine["Godot 4.7 Motor Çalışma Zamanı"]
    WS["Çift Yönlü WebSocket Köprüsü (:stdio / :ws)"]
    RADAR["Yetim Düğüm Bellek Radarı (Orphan Delta)"]
    UI["4-En-Boy Oranlı Duyarlı UI Denetimi"]
  end
  PORT <--> WS
  PRE --> Engine
  DOG --> Engine
  Engine --> RADAR
  Engine --> UI
```

---

### 1. Çift Yönlü WebSocket Köprüsü & ClassDB Oracle (RFC-002)
- **ClassDB Oracle:** Godot 4 yerleşik sınıflarını (`Node`, `Control`, `CharacterBody2D`, `Tween` vb.) metot ve sinyal imzalarıyla doğrular; halüsinasyonları 0'a indirir.
- **Canlı Durum Manipülasyonu:** Aktif oyundan sahne ağacı telemetrisini çeker (`aegis_godot_tree`), sinyal sözleşmelerini listeler (`aegis_godot_signals`) ve güvenli GDScript ifadeleri değerlendirir (`aegis_godot_eval`).

---

### 2. Deterministik Port Yönlendirici & Derleyici Ön-Kontrolü (RFC-035)
- **İzole Port Ataması:** Paralel worktree'ler çakışmasın diye sabit port yönlendirmesi uygulanır (solver: `6850`, qa: `6851`, docs: `6852`, ui: `6853`).
- **200ms Derleyici Ön-Kontrolü (`aegis_godot_validate`):** `--headless --check-only` bayrağı ile sahneleri başlatmadan önce sözdizimi ve tip hatalarını 200 milisaniye altında yakalar.

---

### 3. 3-Kademeli Test Piramidi & Bellek Radarı (RFC-035)
- **GUT / GdUnit4 Test Piramidi:** Birim testler, entegrasyon testleri ve deterministik uçtan uca playtest (`--fixed-fps 60 --time-scale 5.0`).
- **Yetim Düğüm Bellek Radarı:** Her playtest oturumunda `Performance.get_monitor(MONITOR_OBJECT_ORPHAN_NODE_COUNT)` ile sızan sahipsiz nesneleri anında yakalar.
- **Sıfır-Token UI Telemetrisi (`aegis_godot_inspect_ui`):** 16:9, 16:10, 21:9 ve mobil dikey ekranlarda BoundingBox çakışma ve minimum 44px dokunma hedefi denetimi.

---

### 4. RFC 6455 Ping/Pong Heartbeat & Anında RPC Drenajı (RFC-046)
- **RFC 6455 Uyumluluğu:** Godot 4 `WebSocketPeer` veya harici heartbeat monitörleri tarafından gönderilen Opcode `0x9` (Ping) kontrol çerçevelerine aynı yük (payload) ile anında Opcode `0xA` (Pong) yanıtı dönülür.
- **Anında RPC Drenajı (`drainPendingCommands`):** WebSocket bağlantısı koptuğunda veya hata verdiğinde, havuzdaki tüm bekleyen RPC sözleri (promises) 5000ms zaman aşımını beklemeden derhal `disconnected` hatasıyla reddedilir.

---

### 5. Windows İşlem Ağacı Watchdog & Playtest Hata Radarı (RFC-046)
- **Windows Güvenli Sonlandırma:** Windows işletim sisteminde `process.kill(pid, 'SIGKILL')` çağrısının fırlattığı `ERR_UNKNOWN_SIGNAL` hatası engellenmiş; sinyalsiz doğrudan `process.kill(pid)` çağrısına dönüştürülmüştür. Ölü veya negatif PID'ler sessizce yutulur.
- **Playtest Betik Hata Radarı:** Godot motorunun sıfır çıkış koduyla kapandığı durumlarda dahi terminal çıktısı taranarak `SCRIPT ERROR:` ve yetim düğüm artışı (`orphanNodesDelta > 0`) kalite kapısında bloklayıcı hata olarak değerlendirilir.
- **Proaktif Dizin & `.gdignore` Kalkanı:** Worktree oluşturulmadan önce `experimental/` ve `.aegis/` dizinleri oluşturulup `.gdignore` eklenerek motor arka plan kaynak tarayıcısının kilitlenmesi engellenir.

---

### 6. Otonom Godot 4.x UID Senkronizasyonu & Process Tree-Killer (RFC-050)
- **Otonom ResourceUID Üretimi (`GodotUidSynchronizer`):** Godot 4'ün deterministik CRC64/ResourceUID algoritması TypeScript ortamında simüle edilerek görsel editör açılmadan `.gd.uid` dosyaları ve `uid://` tanımlayıcıları üretilir.
- **Sahne Bağlayıcı (`ext_resource Rewiring`):** Dosya sistemi üzerinde taşınan, yeniden adlandırılan veya yeni açılan GDScript'leri kullanan tüm `.tscn` ve `.tres` dosyalarındaki `[ext_resource uid="..." ...]` blokları otonom olarak senkronize edilir; yetim ve kırık bağlar anında raporlanır.
- **Sert Donanımsal Windows Ağaç Katili (`ProcessTreeKiller`):** Windows ortamında asılı kalan veya sonsuz döngüye giren Godot alt süreçleri `taskkill /F /PID <pid> /T` ile derinlemesine temizlenir.
- **CLI Entegrasyonu:** `aegis godot uid:sync [dir]` komutu ile tüm proje tek hamlede taranır ve eşitlenir.

---

### 7. Sahne Anlamsal Merge, Autoload DAG, Sinyal Arity, Görsel Harness & Yetim Monitörü (RFC-051)
- **AST-Farkında 3-Yönlü Sahne Birleştirici (`GodotSceneReconciler`):** `.tscn` ve `.tres` sahnelerini satır bazlı değil AST düğüm ve kaynak bazında birleştiren, `load_steps` sayısını otonom hesaplayan ve Git merge sürücüsü olarak çalışan motor (`aegis godot merge:scene`).
- **Autoload Bağımlılık DAG Çözümleyicisi (`AutoloadDagResolver`):** `project.godot` autoload betiklerinin başlatma sıralarını statik analizle topolojik olarak sıralayan ve döngüsel kilitlenmeleri önleyen mimari (`aegis godot autoload:sort`).
- **Sinyal Arity ve Çift-Varlık Güvencesi (`GD_011`):** Sahne bağlantıları (`.tscn`) ile GDScript ve C# (.NET) hedef metotlarının parametre sayılarını (arity) eşleştiren ve runtime çökmelerini derleme öncesi engelleyen doğrulayıcı (`aegis godot audit:signal-arity`).
- **Döngüsel PackedScene Dedektörü (`CyclicSceneDetector`):** Sahneler arası karşılıklı `[ext_resource]` döngüsel preload kilitlenmelerini engelleyen analiz aracı (`aegis godot audit:scene-cycles`).
- **Sahipsiz UID Süpürücüsü (`GodotUidSweeper`):** Silinen dosyaların bıraktığı `.uid` artıklarını ve bayat UID referanslarını temizleyen otonom araç (`aegis godot uid:prune`).
- **Yazılımsal Framebuffer Altyapısı (`HeadlessFramebufferHarness`):** Bulut CI ve GPU'suz headless sunucularda Mesa OSMesa/WARP/LLVMPipe destekli `--rendering-driver opengl3` off-screen görsel render güvencesi.
- **Yetim Düğüm Telemetri Monitörü (`GodotOrphanMonitor`):** `Performance.OBJECT_ORPHAN_NODE_COUNT` metriklerini gerçek zamanlı izleyen ve çalışma oturumu sonunda sıfır sızıntı (`delta == 0`) garantisi veren bellek bekçisi.

---

### 💻 Godot Substrate 3.0 MCP Araçları Referansı
| MCP Aracı | Parametreler | Görev |
|---|---|---|
| `aegis_godot_status` | Yok | Godot 4 motor yolu, sürüm ve köprü bağlantı durumunu sorgular. |
| `aegis_godot_validate` | `filePath` (str) | GDScript dosyasını motorun yerel derleyicisiyle (~200ms) doğrular. |
| `aegis_godot_playtest` | `projectDir`, `scenarioPath` | Deterministik senaryo testini koşturur ve çökme denetimi yapar. |
| `aegis_godot_inspect_ui` | `projectDir`, `minTouchTarget` | 4 standart ekranda sıfır-token responsive layout analizi yapar. |
| `aegis_godot_tree` | `tscnPath` (str) | SceneTree hiyerarşisini canlı oturumdan veya dosyadan inceler. |
| `aegis_godot_signals` | `className` (str) | ClassDB üzerinden sinyal sözleşmelerini ve dinleyicilerini listeler. |
| `aegis_godot_screenshot` | `outputPath` (opt) | Canlı oyundan yüksek çözünürlüklü framebuffer ekran görüntüsü alır. |
| `aegis_godot_eval` | `expression` (str) | Aktif oturumda güvenli GDScript ifadesi değerlendirir. |

_Published to Aegis Living Memory on: 2026-10-31T11:00:00.000Z_