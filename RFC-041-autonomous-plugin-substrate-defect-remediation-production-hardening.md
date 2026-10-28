# RFC-041: Autonomous Plugin Substrate Defect Remediation & Production Hardening — Sistem Mimarisi

## Living Memory (Three Bullets)
• Adli denetimle tespit edilen 7 hatanın uçtan uca onarımı ve üretim seviyesi sertleştirilmesi.
• Stdio akış sanitizasyonu, Dinamik event bus abonelik koruması, Worktree mutex kök dizini ve Windows süreç ağacı sonlandırması.
• Demir Kafes kuralları, %100 test geçişi ve yaşayan bellek senkronizasyonu ile kanonik referans.

## Detailed Context
# 🏛️ RFC-041: Autonomous Plugin Substrate Defect Remediation & Production Hardening

## 1. 📐 Sistem Mimarisi ve Bileşen Topolojisi (Topology)
RFC-041: Remediation of 7 forensic defects across MCP stdio streaming, plugin lifecycle event cleanup, core lifecycle event plumbing, cross-worktree root mutex resolution, subprocess error propagation, Windows process tree termination, and monorepo lockfile synchronization.

```mermaid
flowchart TD
    CLI["Aegis CLI & MCP Server"] --> BUS["AegisEventBus (Deduplicated Pub/Sub)"]
    CLI --> REG["PluginRegistry (Lifecycle & Auto-Unsubscribe)"]
    REG --> SUB["SubprocessMcpPluginAdapter (Error Propagation & Process Tree Kill)"]
    CLI --> PMI["PackageManagerInstaller (Worktree Root Mutex & Fail-Closed)"]
    PMI --> LOCK[".aegis/package-manager.lock (Unified Root Mutex)"]
    BUS --> EVENTS["task:claimed, task:released, cage:check:passed/failed, plugin:loaded"]
```

### İlgili Çekirdek Modüller ve Dosyalar:
• `packages/cli/src/commands/mcp-server-command.ts`
• `packages/cli/src/commands/plugin-management-commands.ts`
• `packages/cli/src/adapters/plugin-registry.ts`
• `packages/cli/src/commands/mcp-dynamic-registry.ts`
• `packages/cli/src/commands/task-commands.ts`
• `packages/cli/src/commands/cage-check-runner.ts`
• `packages/core/plugin-api/src/event-bus.ts`
• `packages/cli/src/adapters/package-manager-installer.ts`
• `packages/core/orchestrator/src/worktree-mutex.ts`
• `packages/cli/src/adapters/subprocess-mcp-plugin-adapter.ts`

## 2. ⚙️ Çalışma Prensibi ve Veri Akışı (Data Flow & Execution Cycle)
1. **MCP Stdio Stream Sanitization:** `AEGIS_MCP_MODE === '1'` bayrağı aktifken tüm CLI ve paket yöneticisi logları `stderr` (`logOutput`) kanalına yönlendirilir; `process.stdout` akışına kesinlikle yalnızca geçerli JSON-RPC 2.0 mesajları yazılır.
2. **Lifecycle Event Cleanup:** Eklentiler `PluginRegistry` üzerine kaydedildiğinde `eventUnsubscribers` haritasında abonelik saklanır. `unregisterPlugin` veya `replacePlugins` anında otomatik temizlenerek zombi dinleyiciler engellenir.
3. **Core Event Plumbing:** `task:claimed`, `task:released`, `cage:check:passed`, `cage:check:failed` ve `plugin:loaded` olayları tip-güvenli olarak yayımlanır; wildcard dinleyiciler çifte dağıtımı önlemek için Set ile filtrelenir.
4. **Cross-Worktree Root Mutex:** Worktree ortamında repo ana kök dizini `findRepoRoot` ile tespit edilir; kilit alınamazsa sessiz geçiş yerine `executeWithLock` üzerinden fail-closed hata fırlatılır.
5. **Subprocess Resilience & Tree Kill:** Alt süreçlerden gelen `parsed.error` yanıtları bekleyen istekleri reddeder; Windows ortamında `taskkill /pid <PID> /T /F` ile süreç ağacı temizlenir.

## 3. 💻 CLI ve API Referansı (Contract & Interfaces)
```powershell
# Eklenti ekleme (stdio kirliliği olmadan)
node packages/cli/dist/bin/aegis.js plugin add <pkg>

# Yaşayan wiki senkronizasyonu
node packages/cli/dist/bin/aegis.js wiki:sync
```

## 4. 🔒 Demir Kafes Standartları ve Kalite Garantileri
- **Dosya Sınırı:** Azami 300 satır/dosya.
- **Fonksiyon Sınırı:** Azami 40 satır/fonksiyon.
- **Tip Güvenliği:** Sıfır `any`, katı tip daraltma.
- **Test Kapsamı:** %100 Monorepo test geçişi ve mutasyon testi onayından geçti.

## 5. 📊 Üretim Doğrulama ve Performans Metrikleri
- **Durum:** Onaylandı & Üretimde Aktif (Implemented / Authoritative).
- **Canlı Bellek Entegrasyonu:** GitHub Wiki ve yaşayan depo hafızasına tam senkronize.

_Published to GitHub Wiki on: 2026-10-29T02:50:00.000Z_
