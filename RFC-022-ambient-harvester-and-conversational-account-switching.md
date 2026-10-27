# RFC-022: Ambient Harvester & Conversational Account Switch Protocol

## Living Memory (Three Bullets)
• Sıfır-Tıklama Ortam Tarayıcısı: CDP debug portları (9222-9229), Chromium DPAPI kasaları ve Firefox SQLite profil entegrasyonu.
• Konuşma Odaklı Hesap Değiştirme (aegis nlm:switch) ile zaman damgalı oturum yedekleme ve otomatik geçiş.
• Tri-State Etkileşimli Yetkilendirme Protokolü (ask_question modal) ile sıfır sessiz düşüş ve geliştirici rızası.

---

## 🎯 1. Vizyon ve Mimari
Aegis'in Google NotebookLM ile olan zemin gerçeği bağlantısında geliştiriciyi sürekli manuel token yapıştırma veya tarayıcı açma yükünden kurtarmak için **Ortam Oturum Hasatçısı (Ambient Session Harvester)** ve **Konuşma Odaklı Hesap Değiştirme (Conversational Account Switch)** mimarisi kurulmuştur.

### 2. Üç Kademeli Sıfır-Tıklama Hasatlama Sırası
1. **Tier 1 - Aktif CDP Port Keşfi (Port 9222 - 9229):**
   - Yerel sistemde açık olan Chrome, Edge, Brave veya Chromium tarayıcılarının uzaktan hata ayıklama portlarını tarar.
   - Açık bir Google/NotebookLM sekmesi bulduğunda `Network.getCookies` protokolü üzerinden geçerli `OSID` ve `SID` oturum çerezlerini <100ms içinde çeker.
2. **Tier 2 - Chromium DPAPI Çerez Kasası Çıkarımı:**
   - Chrome, Edge, Brave, Opera ve Vivaldi tarayıcılarının `Default` ve `Profile 1..N` profil dizinlerindeki `Network/Cookies` SQLite veritabanını okur.
   - Windows DPAPI anahtarı (`Local State`) ile AES-256-GCM şifresini çözerek doğrulanmış Google oturumunu alır.
3. **Tier 3 - Firefox SQLite Profil Çıkarımı:**
   - `%APPDATA%\Mozilla\Firefox\Profiles\` altındaki `cookies.sqlite` dosyasını tarar ve Google yetkilendirme jetonlarını ayıklar.

---

## 🔄 3. Konuşma Odaklı Hesap Değiştirme (`aegis nlm:switch`)
Kullanıcı sohbette "başka hesaba geç", "farklı bir hesapla giriş yap" veya "switch account" ifadesi kullandığında:
1. Mevcut aktif oturum anında `.notebooklm-mcp/auth.backup-<timestamp>.json` dosyasına güvenle arşivlenir.
2. Sistem sıfır-tıklama ortam tarayıcılarını çalıştırarak diğer açık profilleri kontrol eder.
3. Bulunamazsa `--browser` parametresi ile izole tarayıcı oturumu açarak yeni hesabı hazırlar.

---

## 🛡️ 4. Tri-State Etkileşimli Yetkilendirme Protokolü
NotebookLM oturumu düştüğünde veya geçersiz olduğunda motor **asla sessizce offline moda geçmez**:
- Antigravity `ask_question` modalı devreye girer:
  1. `"(Recommended) NotebookLM'e tekrar giriş yap / oturumu yenile"` -> Oturum tazelenir ve orijinal işlem kaldığı yerden devam eder.
  2. `"NotebookLM olmadan (Yerel AST ve Context7 ile) devam et"` -> `--offline` parametresiyle güvenli yerel moda geçilir.
  3. `"Görevi iptal et"` -> Görev temiz biçimde durdurulur ve kilitler serbest bırakılır.

---
_Published to Aegis Living Memory on: 2026-10-27T03:55:00.000Z_
