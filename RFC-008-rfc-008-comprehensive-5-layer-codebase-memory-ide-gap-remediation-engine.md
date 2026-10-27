# RFC-008: Comprehensive 5-Layer Codebase Memory & IDE Gap Remediation Engine — Sistem Mimarisi

## Living Memory (Three Bullets)
• Temize çekilmiş kanonik sistem mimarisi.
• Demir Kafes kuralları ve test kapılarıyla doğrulanmış üretim spesifikasyonu.
• Sıfır-yanılma (zero-hallucination) garantili resmi teknik referans.

## Detailed Context
# 🏛️ RFC-008: Comprehensive 5-Layer Codebase Memory & IDE Gap Remediation Engine — Sistem Mimarisi

## 1. 📐 Sistem Mimarisi ve Bileşen Topolojisi (Topology)
Aegis 5-Katmanlı Codebase Memory motorunda tespit edilen 7 kritik eksiklik ve mimari boşluk kapsamlı olarak giderilmiştir:
1. **MCP Dispatcher İkincil Araç Eksikliği:** JSON-RPC üzerinden `ast_replace`, `triage`, `find_symbol` ve `trace_relational` araç çağrılarının yönlendirilmemesi.
2. **Kebab vs PascalCase Eşleşme Kopukluğu:** Ajan promptlarında sembol ararken `kebab-case` veya dosya yolu formatındaki girdilerin `resolveSlice` ve `extractMemoryContext` içinde yakalanamaması.
3. **Çoklu Dil ve Godot Kaynak İndeksleme Kapsamı:** `.tscn`, `.tres`, `.rs`, `.go`, `.cpp` dosyalarının varsayılan dizin indeksleme kapsamı dışında kalması.
4. **Silinen Dosyaların Önbellek İhlali:** Bir dosya silindiğinde AST önbelleğinin bayat kalması ve hafıza sızıntısı yaratması.
5. **Context7 Konu Kapsamı:** `godot4::physics`, `godot4::ui` ve `typescript::clean-arch` konularında dinamik motor dokümantasyon eşleşmesinin eksikliği.
6. **Toolchain Senkronizasyonunda Geçici Dizin Sızıntısı:** Birim testlerin küresel `mcp_config.json` dosyasını geçici yollarla kirletme riski.
7. **Web Dashboard Araç Paritesi:** Web Dashboard Action Dispatcher'da `ast_search`, `rtk_compress` ve `context7_query` eylemlerinin bulunmaması.

---

```mermaid
flowchart TD
    CLI["Aegis CLI (/aegis)"] --> ORCH["Orchestrator & Dispatcher"]
    ORCH --> CORE["Core Engine Subsystem"]
    CORE --> CAGE["Iron Cage & Mutation Gate"]
    CAGE --> PROD["Production Master & Worktrees"]
```

### İlgili Çekirdek Modüller ve Dosyalar:
• `packages/core/ast-skeleton/src/codebase-memory-engine.ts`
• `packages/core/ast-skeleton/src/symbol-indexer.ts`
• `packages/core/github-live/src/context7-bridge.ts`
• `packages/core/orchestrator/src/toolchain-sync.ts`
• `packages/web-dashboard/src/server/action-dispatcher.ts`

## 2. ⚙️ Çalışma Prensibi ve Veri Akışı (Data Flow & Execution Cycle)
1. **İstek & Teşhis:** Ajan veya CLI komutu girdi verisini ayrıştırır ve ilgili alt sisteme yönlendirir.
2. **Cerrahi İzolasyon:** Değişiklikler izole worktree üzerinde ve dosya kilidi altında yürütülür.
3. **Demir Kafes Denetimi:** AST seviyesinde satır ve karmaşıklık kuralları katı biçimde denetlenir.
4. **Atomik Birleştirme:** 4-adımlı pipeline ile master dalına güvenle entegre edilir.

## 3. 💻 CLI ve API Referansı (Contract & Interfaces)
```powershell
npm run aegis -- status
```
- **Standart Parametreler:** Sıfır-müdahale, non-interactive ve otomasyon dostu.
- **Hata Yönetimi:** Kısır döngüleri engelleyen Circuit Breaker (Loop Breaker) koruması.

## 4. 🔒 Demir Kafes Standartları ve Kalite Garantileri
- **Dosya Sınırı:** Azami 300 satır/dosya.
- **Fonksiyon Sınırı:** Azami 40 satır/fonksiyon.
- **Test Kapsamı:** %100 Monorepo test geçişi ve %70+ Mutation Testing Gate skoru.

## 5. 📊 Üretim Doğrulama ve Performans Metrikleri
- **Durum:** Onaylandı & Üretimde Aktif (Implemented / Authoritative).
- **Canlı Bellek Entegrasyonu:** GitHub Wiki ve yaşayan depo hafızasına tam senkronize.

_Published to GitHub Wiki on: 2026-10-27T22:07:54.595Z_