# Mimari Spesifikasyon: Sokratik Teşhis, Diyalog & Devre Kesici

## Living Memory (Three Bullets)
• Deterministik 3-Fazlı Durum Makinesi: Semptom Sınıflandırma -> Netleştirme/Hipotez -> Klinik Reçete.
• Sokratik Oturum Kalıcılığı (.aegis/sessions/), Kesintisiz Yeniden Başlatma (--session <id>) ve Akıllı Devre Kesici.
• Kapsanan Kararlar: RFC-014 (Socratic Dialogue Engine), RFC-015 (Interactive Debugging) ve RFC-046 (Session Persistence & Heartbeat).

## 💬 Mimari Spesifikasyon: Sokratik Teşhis, Diyalog & Devre Kesici

Aegis, karmaşık hata teşhislerinde ve belirsiz geliştirici taleplerinde ajanların rastgele kararlar alıp bağlam kayması (context drift) yaşamasını engellemek için klinik bir teşhis ve durum makinesi motoru uygular. Bu spesifikasyon; RFC-014 ve RFC-015 kararlarının sentezidir.

```mermaid
stateDiagram-v2
  [*] --> Semptom: Turn 1 (Hata / Log Girişi)
  Semptom --> Netlestirme: SymptomClassifier & Triangulator
  Netlestirme --> Hipotez: DynamicHypothesisGenerator
  Hipotez --> Recete: Doğrulanmış Hipotez Seçimi
  Recete --> [*]: Demir Kafes Görev Enjeksiyonu (TIP)
  Hipotez --> CircuitBreaker: 3 Kez Ardışık Başarısızlık
  CircuitBreaker --> [*]: Görev Bloke & Kilitler Çözüldü
```

---

### 1. Deterministik 3-Fazlı Durum Makinesi (RFC-014)
- **Turn 1 - Semptom Girişi:** Hata yığın izi (`PolyglotStackTraceParser`) ve konsol çıktıları satır satır ayrıştırılır; hata tipi (RUNTIME_CRASH, PERFORMANCE_REGRESSION, UI_ALIGNMENT_ISSUE, ARCHITECTURE_VIOLATION vb.) sınıflandırılır.
- **Turn 2 - Netleştirme & Hipotez:** Kod tabanı hafızasındaki AST iskeletini ve çağrı ilişkilerini tarayarak hatanın patlama yarıçapını ve kök neden adaylarını triangüle eder (`SymbioticDiagnosticTriangulator`).
- **Turn 3 - Klinik Reçete:** Sadece doğrulanmış hipotez için cerrahi diff, kabul kriterleri ve Demir Kafes satır bütçesi üretilir (`PrescriptionBuilder`).

---

### 2. Akıllı Devre Kesici (Circuit Breaker)
- Bir ajan aynı hata üzerinde ardışık 3 kez başarısız olursa Circuit Breaker tetiklenir.
- Görev derhal `blocked` durumuna çekilir, dosya kilitleri çözülür.
- Ajan kısır döngüde token ve CPU tüketmekten alıkonur; sorun insan geliştiriciye şeffaf olarak iletilir.

---

### 3. Google Antigravity & Etkileşimli Teşhis Uyumu (RFC-015)
- Google Antigravity içindeki `ask_question` aracı ile ajan, belirsizlikleri kullanıcıya çoktan seçmeli olarak sorar.
- Hata teşhisi "kör tahmin" yerine doğrudan kanıta dayalı etkileşimli bir seansa dönüşür.

---

### 4. Sokratik Oturum Kalıcılığı & Disk Yedekleme (RFC-046)
- **Disk Tabanlı Oturum Kalıcılığı:** Tüm teşhis oturumları `.aegis/sessions/<sessionId>.json` dizinine atomik yazma/yeniden adlandırma ile kaydedilir.
- **Kesintisiz Çok Fazlı Devam:** Turn 1, Turn 2 ve Turn 3 aşamaları otomatik diske yansıtılır; CLI üzerinden `aegis debug --session <sessionId>` veya SDK üzerinden `engine.getSession(id)` ile oturumlar motor yeniden başlatılsa dahi kaldığı yerden sürdürülür.

---

### 5. Web Dashboard SSE Canlı Telemetri & Keepalive Sentinel (RFC-046)
- **Ters Vekil ve Zaman Aşımı Koruması:** `DashboardServer` her 15 saniyede bir tüm bağlı istemcilere `: keepalive\n\n` SSE yorumu yayınlayarak Nginx, Cloudflare veya yerel proxy kopmalarını önler.
- **Zarif Temizlik:** Sunucu durdurulduğunda (`stop()`) zamanlayıcı iptal edilir ve açık bağlantılar güvenle sonlandırılır.

---

### 💻 Teşhis ve Diyalog Komut Referansı
| Komut / MCP Aracı | Görev |
|---|---|
| `aegis debug [error]` (`socratic_diagnose`) | Sokratik kanıt tabanlı etkileşimli hata ayıklama oturumu başlatır. |
| `aegis loop:status` | Devre kesici sayaçlarını ve bloke görevleri denetler. |
| `aegis loop:reset [id]` | Sayaçları sıfırlar ve bloke görevi yeniden `ready` yapar. |

_Published to Aegis Living Memory on: 2026-10-28T03:06:11.032Z_