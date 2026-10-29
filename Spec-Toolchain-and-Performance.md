# Mimari Spesifikasyon: Araç Zinciri, Monorepo Hızlandırma & Watchdog

## Living Memory (Three Bullets)
• Turborepo İçerik Adresli Önbellek ve TypeScript Project References (RFC-033) ile %80 daha hızlı derleme.
• Çapraz Platform Süreç Ağacı Watchdog (RFC-028) ve Sıfır Gecikmeli Çevrimdışı Git Substrate (RFC-029/030).
• Kapsanan Kararlar: RFC-025, RFC-027, RFC-028, RFC-029, RFC-030, RFC-033, RFC-047, RFC-048 ve RFC-049 (Doğrudan O(1) Issue Erişimi, HTTP İstemci Ayrıştırması & Komut Haritası Modülerliği).

## ⚡ Mimari Spesifikasyon: Araç Zinciri & Monorepo Performansı

Aegis, geliştirici ve ajan üretkenliğini en üst düzeye çıkarmak için sıfır gecikmeli monorepo derlemesi, süreç ağacı sonlandırma ve offline-resilient Git altyapısı sunar. Bu spesifikasyon; RFC-025, RFC-027, RFC-028, RFC-029, RFC-030 ve RFC-033 kararlarının sentezidir.

```mermaid
flowchart LR
  DEV["Ajan / Geliştirici Aksiyonu"] --> TURBO["Turborepo Hızlandırma (RFC-025)"]
  TURBO --> COMP["TS Project References (composite: true) (RFC-033)"]
  COMP --> WATCHDOG["İşlem Ağacı Watchdog (Tree-Kill SIGKILL) (RFC-028)"]
  WATCHDOG --> WIKI["Sıfır Gecikmeli Wiki Sync Substrate (RFC-029/030)"]
```

---

### 1. TypeScript Project References & Turborepo Hızlandırması (RFC-033, RFC-025)
- **TypeScript Project References:** 14 paketin `tsconfig.json` yapılandırması `composite: true` ve referans bağlantıları ile donatılmıştır. Yalnızca değişen paketler derlenir; tam derleme süreleri %80 kısalır.
- **Turborepo Önbelleği:** Git hook'larında (`pre-commit`, `pre-push`) çalıştırılan test ve derleme adımları Turborepo içerik adresli önbelleği ile korunur; değişmeyen paketlerin testleri 0 milisaniyede tamamlanır (`FULL TURBO`).

---

### 2. Çapraz Platform Süreç Ağacı Watchdog (RFC-028)
- Donan veya zaman aşımına uğrayan süreçler (Node/Godot), Windows üzerinde `taskkill /T /F`, Unix üzerinde süreç grupları (`process.kill(-pid)`) ile tüm alt dallarıyla birlikte temizlenir.
- Arkada hayalet node veya godot süreçleri bırakılmaz; bellek sızıntıları ve port kilitlenmeleri fiziksel olarak engellenir.

---

### 3. Sıfır Gecikmeli Çevrimdışı Git & Wiki Senkronizasyonu (RFC-029, RFC-030)
- **Ağ Zaman Aşımı Eliminasyonu:** Yerel Git radarı ile ağ gecikmesi olmadan yerel önbellek doğrulanır.
- **Çevrimdışı Dayanıklılık:** İnternet bağlantısı kesildiğinde bile yaşayan hafıza yerel disk üzerinde kesintisiz çalışmaya devam eder.
- **Otomatik Eşitleme (`aegis wiki:sync`):** Ağ erişimi sağlandığında yerel commitler uzaktaki GitHub Wiki deposuna atomik olarak aktarılır.

---

### 4. Hassas Görev Watchdog'u, Stdio Drenajı & AST Döngü Kalkanı (RFC-047)
- **Hassas Sahipsiz Görev Dedektörü (`OrphanTaskReclaimer`):** `@issue-solver` gibi `@` önekli ajan rollerini otomatik normalize ederek worktree dosya kilitleriyle eşleştirir; aktif ajanların görevlerinin sahte hayalet görev sayılarak geri alınmasını engeller.
- **Güvenli Süreç Drenajı (`HeartbeatMonitor`):** Alt süreç sonlandığında (`exit`) 500ms'lik stdio drenaj zamanlayıcısı başlatılarak miras kalan borular (pipes) yüzünden CI kilitlenmesi yaşanması önlenir.
- **AST Grep Sonsuz Döngü Kalkanı (`AstGrepBridge.find`):** Sıfır uzunluklu regex eşleşmelerinde `regex.lastIndex++` ilerletmesi yapılarak CPU'yu %100 kilitleyen sonsuz döngüler fiziksel olarak engellenir.
- **Kanonik MCP Güvenlik Kalkanı (`MCPSecurityManager`):** Dizin dışına çıkış denetimleri `path.relative` ile kanonik olarak yapılır; denetim günlüğü 500 kayıtla sınırlandırılarak bellek sızıntıları önlenir.

---

### 5. GitHub Live Direnci, Wiki Dal Esnekliği & Orchestrator Kalkanı (RFC-048)
- **GitHub Live İkincil Rate-Limit ve Sayfalama (`GitHubLiveAdapter`):** GitHub API ikincil hız limitlerini (HTTP 403 `secondary rate limit`) üstel geri çekilmeyle yönetir; PR filtrelemesi (`!raw.pull_request`) ile issue listelerini 500 öğeye kadar sayfalayarak tam derinlikte çeker.
- **Dinamik Wiki Dal Çözümleme (`WikiSyncRadar` & `WikiAdapter`):** Yerel `HEAD`, uzak `origin/main` ve `origin/master` referanslarını dinamik olarak çözümler (`resolveDefaultBranch`); modern ve klasik repolar arasında ref hatası almadan Wiki'yi eşitler.
- **Bellek-İçi Kimlik Doğrulama Güvenliği (`cleanGitEnv`):** GitHub token'ı diske veya `.git/config`'e asla düz metin yazılmaz; dinamik `http.extraHeader` ile bellek-içi maskelenir (`getWikiRemoteUrl`).
- **Orchestrator Kabuk Enjeksiyon Kalkanı (`IdeLauncher.sanitizePath`):** IDE başlatma komutlarında `&`, `|`, `;`, `` ` ``, `$` kabuk meta-karakterleri filtrelenir; Windows spawn çağrılarında kabuk bayrağı olmadan güvenli çalıştırma sağlanır.

---

### 6. Doğrudan O(1) Issue Erişimi, HTTP İstemci Ayrıştırması & Komut Haritası Modülerliği (RFC-049)
- **Doğrudan O(1) Issue Erişimi (`GitHubLiveAdapter.getIssue` & `GitHubClient.fetchIssue`):** Tekil issue aramalarında tüm deponun sayfalanarak taranması (O(N) scan) engellenmiştir; doğrudan `GET /repos/{owner}/{repo}/issues/{issueNumber}` uç noktası çağrılarak O(1) hızında getirilir.
- **Modüler HTTP Taşıma Katmanı (`GitHubHttpClient`):** REST ve GraphQL ağ istekleri, üstel geri çekilmeli ikincil rate-limit yönetimi ve kota çözümlemesi ayrık bir HTTP katmanına devredilmiştir.
- **CLI Komut Haritası Ayrıştırması (`command-registry.ts`):** 58 komutluk monolithic dispatch haritası `aegis.ts` içerisinden `command-registry.ts`'ye taşınarak ana giriş noktası 70 satıra indirilmiştir.

---

### 💻 Araç Zinciri Komut Referansı
| Komut | Görev |
|---|---|
| `npm run build` | Turborepo ve TS Project References ile artımlı monorepo derlemesi yapar. |
| `npm test` | İçerik adresli önbellek ile birim testleri anında koşturur. |
| `aegis wiki:sync [--force]` | Canlı GitHub Wiki ile yerel yaşayan belleği çift yönlü eşitler. |
| `aegis ide:sync` | MCP sunucularını ve becerileri tüm desteklenen editörlere dağıtır. |

_Published to Aegis Living Memory on: 2026-10-28T03:06:11.032Z_