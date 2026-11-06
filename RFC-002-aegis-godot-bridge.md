# RFC-002: Aegis Godot Engine Otonom Köprü ve Görsel Denetim Mimarisi — Sistem Mimarisi

## Living Memory (Three Bullets)
• Temize çekilmiş kanonik sistem mimarisi.
• Demir Kafes kuralları ve test kapılarıyla doğrulanmış üretim spesifikasyonu.
• Sıfır-yanılma (zero-hallucination) garantili resmi teknik referans.

## Detailed Context
# 🏛️ RFC-002: Aegis Godot Engine Otonom Köprü ve Görsel Denetim Mimarisi — Sistem Mimarisi

## 1. 📐 Sistem Mimarisi ve Bileşen Topolojisi (Topology)
Godot Engine projelerinde çalışan otonom kodlama ajanları üç kritik sürtünmeyle karşılaşır:
1. **Belge Şişkinliği (Token Bloat):** Git deposuna `godot-docs` yüklemek veya tam API belgelerini prompt bağlamına dökmek LLM token limitlerini tüketir. Bunun yerine Godot motorunun yerel `--doctool` ve runtime `ClassDB` oraclesi kullanılmalıdır.
2. **Görsel Körlük (Visual Blindness):** Ajanlar GDScript kodunu yazsa da Control ve CanvasItem hiyerarşilerinde düğümlerin 16:9, 21:9, 16:10 ve 9:16 çözünürlüklerde üst üste binip binmediğini göremez. Sıfır-token JSON bounding-box telemetrisi ile görsel doğrulama şarttır.
3. **Manuel Kurulum Sürtünmesi:** Yeni veya mevcut bir Godot projesine Aegis köprüsünün entegrasyonu tek bir komutla (`aegis godot init`) tamamlanmalıdır.

---

```mermaid
flowchart TD
    CLI["Aegis CLI (/aegis)"] --> ORCH["Orchestrator & Dispatcher"]
    ORCH --> CORE["Core Engine Subsystem"]
    CORE --> CAGE["Iron Cage & Mutation Gate"]
    CAGE --> PROD["Production Master & Worktrees"]
```

### İlgili Çekirdek Modüller ve Dosyalar:
• Çekirdek motor ve ayrıştırıcı bileşenleri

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

_Published to GitHub Wiki on: 2026-11-06T16:00:59.768Z_