# Mimari Spesifikasyon: Git Worktree İzolasyonu, Kilitler & TIP Protokolü

## Living Memory (Three Bullets)
• Fiziksel Git Worktree İzolasyonu (solver, qa, docs, ui) ve Çakışmasız Muteks Dosya Kilitleri (.aegis/locks.json).
• Task Ingestion Protocol (TIP) ile çekme tabanlı görev kuyruğu ve 4-Aşamalı Atomik Birleştirme Boru Hattı.
• Kapsanan Kararlar: RFC-013, RFC-019, RFC-026, RFC-034, RFC-044, RFC-045.

## 🌲 Mimari Spesifikasyon: Worktree İzolasyonu, Kilitler & TIP

Aegis, bağımsız LLM ajanlarının tek bir depoda kaos yaratmadan, eş zamanlı ve çakışmasız çalışmasını sağlamak için fiziksel Git worktree izolasyonu ve çekme tabanlı TIP (Task Ingestion Protocol) mimarisi uygular. Bu spesifikasyon; RFC-013, RFC-019, RFC-026, RFC-034, RFC-044 ve RFC-045 kararlarının sentezidir.

```mermaid
flowchart TD
  ISSUE["GitHub Issue (Projects v2)"] --> INJECT["aegis task:inject <id> [agent]"]
  INJECT --> INBOX[".aegis/task-inbox.json (Staged TIP Kutusu)"]
  INBOX --> PULL["aegis task:pull [role] (task_inbox_pull)"]
  PULL --> CLAIM["aegis task:claim <id> (PID-Zenginleştirilmiş Kilitler .aegis/locks.json)"]
  CLAIM --> WT["İzole Worktree (solver, qa, docs, ui)"]
  WT --> GATE["Multimodal Kalite Kapısı (verify:task)"]
  GATE --> MERGE["4-Aşamalı Atomik Merge (withMergeLock + Rollback Guard)"]
  MERGE --> RELEASE["aegis task:release (Kilitler Çözüldü & Done)"]
```

---

### 1. Fiziksel Worktree İzolasyonu & Ajan Rozetleri (RFC-026, RFC-034)
- **`experimental/solver` (`aegis/solver`):** `🛠️ [ISSUE SOLVER] AKTİF` — Kod onarımı, TDD ve Demir Kafes.
- **`experimental/qa` (`aegis/qa`):** `🎯 [QA HUNTER] AKTİF` — UI denetimi, BoundingBox çakışması ve playtesting.
- **`experimental/docs` (`aegis/docs`):** `📚 [DOC ARCHITECT] AKTİF` — GitHub Wiki, mimari RFC ve zemin araştırması.
- **`experimental/ui` (`aegis/ui`):** `🎨 [UI SPECIALIST] AKTİF` — Arayüz sahneleri, temalar (*.tres) ve duyarlı düzenler.

---

### 2. Çatışmasız Muteks Dosya Kilitleri (`.aegis/locks.json`)
Ajanlar görev üstlendiğinde hedef dosyalar kilitlenir; diğer ajanların aynı anda o dosyalara müdahale etmesi fiziksel olarak engellenir:
- `task_claim` çağrısı atomik olarak muteks kilidini kaydeder.
- `lock_status` ile aktif kilitler şeffaf biçimde listelenir.
- Görev tamamlandığında veya iptal edildiğinde kilitler anında serbest bırakılır.

---

### 3. 4-Aşamalı Atomik Birleştirme Boru Hattı (RFC-013, RFC-019, RFC-045)
1. **Aşama 1 - Multimodal Doğrulama:** Demir Kafes + Birim Testler + Mutasyon Kapısı + Playtest doğrulanır.
2. **Aşama 2 - Upstream Rebase:** Geliştirme dalı güncel `master` üzerine rebase edilir. Rebase çakışmasında `abortRebase` çalıştırılır ve ajan dalı pre-merge SHA'sına geri döndürülür.
3. **Aşama 3 - Hızlı İleri / Atomik Birleştirme:** `withMergeLock` muteks kilidi ve ana depo `withStashGuard` koruması altında fast-forward veya atomik merge commit ile master güncellenir.
4. **Aşama 4 - Dinamik Kardeş Eşitleme (Sibling Sync):** Tüm paralel worktree'ler kullanıcı değişikliklerini korumak için stash korumalı olarak master ile eşitlenir.

---

### 4. TIP Concurrency Hardening, Async Heartbeat & Deadlock Reclaim (RFC-044)
Çoklu worktree ortamında eşzamanlı ajan yürütmelerinin sertleştirilmesi:
1. **Worktree Kök Dizin Sabitlemesi (`findRepoRoot`):** Worktree dizinlerinden çalıştırılan TIP komutları `.git` dosyasını izleyerek kök depoyu bulur; izole sahte kuyruk oluşması engellenir.
2. **Atomik Muteks Korumalı Dosya Yazımı:** `.aegis/task-inbox.json` okuma ve yazma döngüleri `WorktreeMutex` ile korunur. Yazma işlemi `.tmp.${pid}.${Date.now()}` geçici dosyasına yazılıp `renameSync` ile atomik taşınır.
3. **Dinamik Rol Çözümlemesi:** `task:release` ve `task_release` çağrılarında rol argümanı belirtilmediğinde kilitler varsayılan 'issue-solver' yerine görevdeki `claimedBy` / `role` kimliğine göre çözümlenir.
4. **Asenkron Blokajsız Kilit (`acquireAsync`):** V8 olay döngüsünü `Atomics.wait` ile dondurmak yerine `setTimeout` tabanlı asenkron kilit edinimi sağlanır.
5. **5s Heartbeat Radarı & Bayatlık Tespiti:** Kilitli süreç 5 saniyede bir `heartbeat` dosyası günceller; `Date.now() - heartbeatMtime > 15000` kuralı ile 60 saniyeyi aşan uzun derleme/test görevlerinde kilit çalınması önlenir.
6. **Deterministik Stash İndeks Hassasiyeti:** `withStashGuard` her saklamayı `aegis-guard-<pid>-<ts>` olarak etiketler ve `findStashIndex` ile doğrudan hedef `stash@{N}` girdisini geri yükler.
7. **Otonom Deadlock Geri Kazanım Aracı (`lock_reclaim`):** `aegis lock:reclaim [--force]` ve `aegis_reclaim_locks` yetkili MCP aracı ile ölü süreç kilitleri otonom temizlenir.

---

### 5. Multi-Agent Consensus, Dynamic Worktree Sync & File Mutex Precision (RFC-045)
Çok ajanlı otonom eşzamanlılığın uçtan uca sertleştirilmesi:
1. **Kanonik Kök Dizin Tespiti (`findRepoRoot`):** Git worktree alt dizinlerindeki `gitdir: <path>` işaretçisi taşıyan `.git` dosyaları ayrıştırılarak gerçek monorepo kökü belirlenir; hayalet `.aegis/` dizinleri ve ayrık kilitler engellenir.
2. **Birincil Dal Koruması (`getPrimaryBranch`):** Alt worktree içinde çalışıldığında dalın yanlışlıkla `aegis/solver` veya `experimental/*` olarak algılanması önlenir; birincil dal mutlak kök üzerinden okunur (varsayılan: `master`).
3. **PID-Zenginleştirilmiş Kilit Verisi (`FileLockData`):** `.aegis/locks.json` içindeki düz dize sahipliği `{ agent, pid, acquiredAt, worktree }` yapısına dönüştürülmüştür. Bu sayede `isPidAlive(lock.pid)` ile ölü ajan süreçleri tespit edilir ve `--force` gerekmeksizin sıfır-tıklama ile kilitler kurtarılır.
4. **Zombi Rebase Önleme & Rebase Çatışma Güvencesi:** `branch:sync` ve `MergePipeline` rebase işlemlerinde çakışma çıktığında derhal `git rebase --abort` tetiklenir; worktree rebase-apply/rebase-merge durumunda kilitli kalmaz.
5. **Çapraz Süreç Birleştirme Muteksi (`withMergeLock`):** Eş zamanlı birden fazla ajanın ana dala merge denemesi `.aegis/merge.lock` ve süreç içi FIFO vaat zinciri ile sıraya alınır.
6. **Gerçek Pre-Merge Geri Alma (`rollbackAgent`):** Aşama 2 veya Aşama 3 başarısız olduğunda ajanın worktree'si işlem öncesi kaydedilen `preMergeSha` commit'ine `git reset --hard` ile geri döndürülür.
7. **Merkezi Kod Tabanı Hafıza Deposu (`MemoryDiskStore.getMemoryRoot`):** Hafıza ve AST önbellekleri (`.aegis/memory/`), worktree alt dizinlerinde kopyalanmak yerine doğrudan ana deponun kök dizininde toplanır.

---

### 💻 Worktree & TIP Komut ve MCP Referansı
| Komut / MCP Aracı | Görev |
|---|---|
| `aegis status` (`worktree_status`) | Worktree durumlarını ve aktif dosya kilitlerini raporlar. |
| `aegis task:list` (`task_list`) | TIP görev kuyruğundaki işleri listeler (ready, in_progress, blocked). |
| `aegis task:inject <id> [agent]` | Cerrahi prompt hazırlayıp görevi TIP kutusuna enjekte eder. |
| `aegis task:pull [agent]` (`task_inbox_pull`) | Ajanın sıradaki sahnelenmiş görevini çeker. |
| `aegis task:claim <id> [agent]` (`task_claim`) | Görevi ajan için üstlenir ve dosya kilitlerini edinir. |
| `aegis task:release <id> [status]` (`task_release`) | Görevi tamamlar ve kilitleri serbest bırakır. |
| `aegis lock:reclaim [--force]` (`lock_reclaim`) | Ölü süreç kilitlerini ve deadlock'ları otonom temizler. |
| `aegis merge <agent>` | 4-aşamalı atomik merge pipeline çalıştırır (withMergeLock korumalı). |
| `aegis branch:sync [agent|--all]` | Worktree dallarını master ile stash-korumalı ve rebase-abort güvenceli eşitler. |

_Published to Aegis Living Memory on: 2026-10-29T20:00:00.000Z_
