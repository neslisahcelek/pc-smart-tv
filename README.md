# 📺 Smart TV Launcher & Mobil Kumanda

Smart TV özelliği olmayan, yavaşlayan veya uygulaması eksik televizyonları; **HDMI ile TV'ye bağlı bir bilgisayar (Windows, macOS veya Linux)** ve **aynı ağdaki herhangi bir telefon, tablet veya tarayıcı (Android, iPhone, iPad vb.)** üzerinden yönetilen modern bir Akıllı TV'ye dönüştüren, **sıfır ek donanım ve sıfır uygulama kurulumu** gerektiren yerel kontrol sistemi.

> [!NOTE]
> **Platform Desteği:** Web tabanlı TV arayüzü (`/tv`), mobil kumanda (`/remote`), Dizi Takip Sistemi, Chrome Uzantısı, YouTube entegrasyonu ve Vestel/MB-serisi Smart TV ağ kumandası **tüm işletim sistemlerinde ve tüm modern tarayıcılarda** çalışır. İşletim sistemi düzeyindeki kablosuz Touchpad/Klavye simülasyonu, bilgisayar ana ses kontrolü (CoreAudio) ve tek tıkla arka plan/açılış betikleri (`scripts/`) ise **Windows 10/11** için yerleşik olarak sunulur.

---

## 📑 İçindekiler
- [🎯 Bu Proje Neye Çözüm Buluyor?](#-bu-proje-neye-çözüm-buluyor)
- [🏗️ Sistem Nasıl Çalışır?](#️-sistem-nasıl-çalışır)
- [✨ Temel Özellikler](#-temel-özellikler)
- [🚀 Kurulum ve Başlatma](#-kurulum-ve-başlatma)
- [📱 Telefondan Bağlanma Rehberi](#-telefondan-bağlanma-rehberi)
- [🧩 İsteğe Bağlı Eklentiler (Chrome Uzantısı & iOS Kestirmesi)](#-isteğe-bağlı-eklentiler-chrome-uzantısı--ios-kestirmesi)
- [📂 Proje Yapısı](#-proje-yapısı)
- [🔒 Güvenlik & Kişisel Chrome Profili Güvencesi](#-güvenlik--kişisel-chrome-profili-güvencesi)
- [🧪 Test ve Kalite Kontrolü](#-test-ve-kalite-kontrolü)
- [🔧 Sorun Giderme](#-sorun-giderme)

---

## 🎯 Bu Proje Neye Çözüm Buluyor?

### ❌ Yaşanan Sorunlar
1. **Akıllı TV Özelliği Olmayan veya Yavaşlayan Televizyonlar:** Smart TV özelliği bulunmayan ya da işletim sistemi eskidiği için uygulama açamayan televizyonlarda film/dizi izlemek için pahalı TV Box (Apple TV, TV Stick vb.) almak gerekir.
2. **Koltuktan Kalkma ve Hantal Donanımlar:** Bilgisayarı TV'ye HDMI ile bağlayıp izlerken ses açmak, sonraki bölüme geçmek, reklam atlamak veya sekme değiştirmek için sürekli koltuktan kalkmak ya da salonda kaba kablosuz klavye/fare bulundurmak konforu bozar.
3. **Kişisel Oturumların ve Şifrelerin Kaybolması:** Standart TV kutuları veya üçüncü parti medya merkezleri (Kodi vb.), bilgisayarınızdaki Google Chrome'da hazır bulunan oturumlarınızı (Netflix, Prime Video, YouTube, Apple TV+, Max, yerli/yabancı dizi siteleri, kayıtlı şifreler ve reklam engelleyiciler) kullanamaz.
4. **Kullanışsız Mobil Kumanda Uygulamaları:** Telefondan PC kontrolü sağlayan klasik uygulamalar App Store kurulumu ister, reklam barındırır, bağlantı kopmalarında zorluk çıkarır ve hem bilgisayar sesini hem de fiziksel TV kumandasını tek ekranda birleştiremez.

### ✅ Bu Projenin Getirdiği Çözüm
* **Her Televizyonu Eksiksiz Smart TV Yapar:** Ekstra donanım masrafı yapmadan, HDMI girişi olan herhangi bir televizyonu veya monitörü bilgisayarınızın gücüyle çalışan hızlı bir Akıllı TV'ye dönüştürür.
* **Uygulama Yüklemeden Telefonla Kontrol:** Telefona hiçbir uygulama indirmeden; Android (Chrome, Firefox vb.) veya iOS/iPadOS (Safari, Chrome) dahil **herhangi bir tarayıcıdan** aynı Wi-Fi üzerinden saniyeler içinde bağlanan şık bir kumanda ve **60 FPS akıcı touchpad** sunar.
* **Kendi Chrome Profilinizi ve Şifrelerinizi Korur:** Ayrı veya boş bir tarayıcı profili açmaz; kendi varsayılan Chrome profilinizdeki tüm açık oturumları, çerezleri, şifreleri ve eklentileri doğrudan TV ekranına taşır.
* **Çift Yönlü Ses & Fiziksel TV Kontrolü:** Windows'ta CoreAudio entegrasyonu ile bilgisayarın ana sesini yönetir; ayrıca işletim sisteminden bağımsız olarak aynı ağdaki **Vestel / MB-serisi Smart TV'lerin** (Vestel, Toshiba, Regal, JVC vb.) kendi sesini, HDMI kaynağını ve gücünü doğrudan kumandadan kontrol edebilir.
* **Dizi & Medya Odaklı Deneyim:** İzlediğiniz dizilerin sezon/bölüm bilgisini otomatik kaydeder, oynatıcı önü reklamları otomatik geçer ve tek dokunuşla bir sonraki bölüme (`+1`) atlar.

---

## 🏗️ Sistem Nasıl Çalışır?

Bu projede görüntü telefona aktarılmaz; **görüntü ve ses bilgisayardan HDMI kablosuyla doğrudan TV'ye gider.** Telefonunuz veya tabletiniz ise aynı ev Wi-Fi ağı üzerinden bilgisayardaki yerel Node.js sunucusuna WebSocket ile bağlanarak milisaniyelik gecikmeyle çalışan kablosuz bir kumanda ve touchpad görevi görür:

```mermaid
flowchart LR
  Phone["📱 Telefon / Tablet Tarayıcı<br/>(Android, iOS, iPadOS — /remote)"] <-->|"Yerel Wi-Fi<br/>(HTTP & WebSocket :3000)"| Server["💻 Bilgisayar / Sunucu<br/>(Node.js — Windows'ta CoreAudio & Mouse API)"]
  Server -->|"Tam Ekran Kişisel Chrome<br/>(HDMI Görüntü & Ses)"| TVUI["🖥️ TV Arayüzü (/tv)<br/>& Dizi / Video Sekmeleri"]
  Ext["🧩 Chrome Uzantısı<br/>(Bölüm Takibi & Reklam Geçici)"] <-->|"localhost API"| Server
  Server -.->|"İsteğe Bağlı Yerel Ağ<br/>(SSDP / UPnP / Sanal Kumanda)"| PhysicalTV["📺 Fiziksel Smart TV<br/>(Vestel / Toshiba / Regal)"]
```

1. **Yerel Sunucu (`src/server`):** Bilgisayarda arka planda çalışır; WebSocket komutlarını dinler, dizi takibi/YouTube/Vestel TV yönetimini tüm platformlarda sunar. Windows'ta ek olarak sistem ses seviyesini (CoreAudio) ve fare/klavye hareketlerini (`mouse_event`) işletim sistemi düzeyinde uygular.
2. **TV Ekranı (`/tv`):** HDMI ile bağlı TV'de kişisel Chrome profilinizle tam ekran uygulama modunda açılan büyük ekran (10-foot) başlatıcı arayüzüdür.
3. **Mobil Kumanda (`/remote`):** Telefon tarayıcısında açılan; Touchpad, Medya/Diziler, YouTube ve TV/PC Kumandası sekmelerinden oluşan kontrol panelidir.
4. **Chrome Uzantısı (`extension/`):** Tarayıcıda izlediğiniz dizi bölümlerini otomatik algılayıp sunucuya kaydeder ve video öncesi reklamları otomatik geçer.

---

## ✨ Temel Özellikler

### 🖥️ 1. 10-Foot TV Arayüzü (`/tv`)
* **Stageshow Bento Grid Mimarisi:** En son izlenen diziyi öne çıkaran 2x1 Hero kartı (16:9 afiş, sezon/bölüm rozeti ve tek tıkla devam etme), canlı sistem ses göstergesi ve YouTube çekmecesi.
* **Büyük Ekran Tasarımı & Akıllı Odak:** Uzaktan rahat okunan açık/koyu tema, geniş kartlar ve tam klavye/kumanda yön tuşu navigasyonu (*Spatial Navigation*).
* **Platform & Dizi Kısayolları:** Netflix, YouTube, Prime Video, Apple TV+, Max, GAİN ve sık kullanılan dizi sitelerine anında erişim.
* **Kişiselleştirilebilir Düzen:** Kumanda üzerinden bölümleri ve kartları yeniden sıralama, gizleme veya yeni özel site kısayolu ekleme.
* **QR Kod ile Eşleşme:** Ekrandaki yerel ağ QR kodunu telefon kamerasına okutarak kumandaya saniyeler içinde bağlanma.

### 📱 2. Evrensel Web Kumanda (`/remote` — Android, iOS, iPadOS & Tarayıcılar)
* **4 Sekmeli Ergonomik Arayüz:** *Mouse (Touchpad)*, *Medya (Kayıtlı Diziler & Platformlar)*, *YouTube* ve *Kumanda (D-Pad & Ses)* sekmeleri.
* **Gerçek Sistem & TV Ses Kontrolü:** Windows'ta CoreAudio COM entegrasyonu ile bilgisayarın ana sesini; ayrıca tüm platformlarda ağdaki Vestel/MB-serisi TV'nin sesini kaydırıcı (slider), butonlar veya sessize alma (mute) ile anlık yönetme.
* **Odak Çalmayan Akıllı Başlatma:** Dizi izlerken kumandayı açtığınızda izlediğiniz videoyu bölmez; TV arayüzünü istediğiniz an üst bardaki **`🖥️`** butonuna tek dokunuşla açabilir veya öne getirebilirsiniz (dilerseniz `.env` üzerinden otomatik açılmayı da etkinleştirebilirsiniz).

### 🖱️ 3. 60 FPS Kablosuz Trackpad & Medya Tuşları
* **Hassas Dokunmatik Mouse:** İvmelenmeli imleç kontrolü, tek parmak sol tık, iki parmak sağ tık, uzun basma sağ tık, çift tık ve basılı tutup sürükleme (pencere taşıma / metin seçimi).
* **Çift Modlu Scroll:** İki parmakla serbest kaydırma veya sağ kenardaki özel başparmak şeridiyle (*thumb scroll strip*) pürüzsüz sayfa kaydırma.
* **İnteraktif Jest Rehberi:** Touchpad üzerindeki **`✨`** butonuna dokunarak tüm dokunmatik hareketleri canlı animasyonlarla görme ve test etme.
* **Hızlı Video Tuşları:** Tek dokunuşla `⏯ Oynat/Durdur` (Space/Media Key), `⏪ 10 sn Geri`, `⏩ 10 sn İleri`, `⛶ Tam Ekran` (F), `🔇 Sessiz` (M), `Sekme Değiştir` (Tab), `Backspace`, `Enter` ve `Esc`.

### 🍿 4. Dizi Takip Sistemi & Reklam Geçici Chrome Uzantısı
* **Otomatik Bölüm Hafızası:** İzlediğiniz dizilerin sezon ve bölüm bilgilerini algılayıp `data/progress.json` dosyasına ve isteğe bağlı olarak Chrome'daki `'dizi'` yer imleri klasörüne kaydeder (ilk kurulumda mevcut Chrome/Edge `'dizi'` yer imlerinizi de içe aktarabilir).
* **Tek Dokunuşla Sonraki Bölüm (`+1`):** Kumandadan `+1 Sonraki Bölüm` butonuna basarak bölüm numarasını ve URL'sini otomatik artırıp yeni bölümü TV'de açma.
* **Otomatik 16:9 Dizi Afişleri:** TVMaze API üzerinden yüksek çözünürlüklü dizi arka plan ve posterlerini otomatik çeker.
* **⚡ Oynatıcı Önü Reklam Geçici (`extension/adSkipper.js`):** Dizi sitelerindeki gömülü video oynatıcılarda sayaç biter bitmez *"Reklamı Geç / Skip Ad"* butonlarına otomatik tıklar, sahte dış bağlantı tuzaklarını ayırt eder, reklam süresince videoyu sessize alıp hızlandırır (dizi başlayınca sesi ve hızı normale döndürür) ve tıklama sırasında açılan istenmeyen reklam sekmelerini otomatik kapatır.

### 📺 5. YouTube, "Daha Sonra İzle" & Paylaşım Kısayolları
* **Telefonda Ara, TV'de Oynat:** Telefonda YouTube araması yapıp seçilen videoyu TV'de anında başlatma (API kotasını korumak için 15 dk önbellek ve rate-limit içerir).
* **API Anahtarsız Yedek Mod:** `YOUTUBE_API_KEY` tanımlanmasa bile doğrudan YouTube linki yapıştırarak oynatma ve TV tarayıcısında arama açma sorunsuz çalışır.
* **"Daha Sonra İzle" Çekmecesi:** Oynatma listesindeki videoları listeleme, izlenenleri gizleme (`🗑 Kaldır`) ve geri alma.
* **Kısıtlı Video Desteği:** Gömülü oynatılması kısıtlı (Hata 101/150) videoları algılayıp tek dokunuşla doğrudan YouTube sekmesinde tam ekran açma.
* **iOS Paylaşım Kestirmesi:** iPhone YouTube veya Safari uygulamasından *"Paylaş -> TV'de Oynat"* ile kumandayı bile açmadan videoyu TV'ye gönderme.

### 📡 6. Fiziksel Smart TV Ağ Kumandası (Vestel & MB-Serisi)
* **Otomatik Ağ Keşfi:** Yerel Wi-Fi ağındaki Vestel tabanlı televizyonları (*Vestel, Toshiba, Regal, Hitachi, JVC, Telefunken, Finlux, SEG*) SSDP ve alt ağ taramasıyla otomatik bulur (`Ağda TV Ara`).
* **Fiziksel Kumandasız Kontrol:** TV'nin kendi donanım sesini (UPnP 0–100 gerçek zamanlı senkronizasyon), güç açma/kapama, HDMI/kaynak (`SOURCE`) geçişi, kanal değiştirme, rakam tuş takımı ve **Favori Kanallar** listesini yönetir.
* **Otomatik Kapanma Önleyici (Keep-Awake):** Bilgisayar HDMI üzerinden bağlıyken televizyonun "sinyal/etkileşim yok" diyerek kendi kendine kapanmasını belirli aralıklarla sessiz sinyal göndererek engeller.

---

## 🚀 Kurulum ve Başlatma

### Gereksinimler
* **Kumanda Cihazı (İstemci):** Modern bir web tarayıcısına sahip **herhangi bir telefon, tablet veya bilgisayar** (Android Chrome/Firefox, iPhone/iPad Safari/Chrome vb.).
* **Sunucu Bilgisayar:** [Node.js 18+](https://nodejs.org/) ve **Google Chrome** çalıştırabilen, TV'ye HDMI ile bağlı **Windows, macOS veya Linux** bilgisayar.
  * *Tam özellikler (Touchpad/Klavye simülasyonu, sistem ana sesi, otomatik Chrome başlatma ve `scripts/` kısayolları) Windows 10/11 üzerinde yerleşik çalışır.*
* **Ağ:** Bilgisayar ve kumanda cihazı aynı yerel ağa (Wi-Fi / Ethernet LAN) bağlı olmalıdır.

### Adım 1: Projeyi İndirin ve Bağımlılıkları Yükleyin
```powershell
git clone https://github.com/neslisahcelek/pc-smart-tv.git
cd pc-smart-tv
npm install
```

### Adım 2: Ortam Dosyasını (`.env`) Hazırlayın
Örnek yapılandırma dosyasını `.env` adıyla kopyalayın:
```bash
# macOS / Linux / Git Bash:
cp .env.example .env

# Windows PowerShell:
Copy-Item .env.example .env
```

Varsayılan ayarlar doğrudan çalışmaya hazırdır. İhtiyacınıza göre `.env` içindeki değerleri özelleştirebilirsiniz:

| Değişken | Varsayılan | Açıklama |
| :--- | :--- | :--- |
| `PORT` | `3000` | Sunucu, `/tv` arayüzü ve `/remote` kumandasının çalışacağı port. |
| `ALLOW_LAN` | `true` | `true` olduğunda aynı Wi-Fi'daki telefonların bağlanmasına izin verir (`HOST=0.0.0.0`). |
| `AUTO_LAUNCH_TV` | `false` | `true` yapılırsa telefondan kumanda açıldığında (TV bağlı değilse) bilgisayarda TV ekranını otomatik başlatır. İzlediğiniz videonun bölünmemesi için `false` bırakıp kumandadaki **`🖥️`** butonuyla açmanız önerilir. |
| `YOUTUBE_API_KEY` | *(Boş)* | İsteğe bağlı. Kumanda içinden YouTube arama sonuçlarını ve oynatma listesini çekmek için YouTube Data API v3 anahtarı. Boş bırakılırsa doğrudan link yapıştırma ve TV'de arama çalışmaya devam eder. |
| `YOUTUBE_PLAYLIST_ID` | *(Boş)* | İsteğe bağlı. Kumandada "Sonra İzle" listesi olarak görünecek herkese açık / liste dışı YouTube oynatma listesi kimliği (`YOUTUBE_API_KEY` gerektirir). |
| `PROGRESS_TOKEN` | *(Boş)* | İsteğe bağlı. `/api/progress` uç noktaları ve Chrome uzantısı için ek yerel kimlik doğrulama parolası. |
| `CUSTOM_SHORTCUTS_JSON` | *(Boş)* | İsteğe bağlı. Başlangıçta eklenecek özel platform kısayolları (JSON dizisi formatında; bkz. `.env.example`). |
| `VESTEL_TV_IP` | *(Boş)* | İsteğe bağlı. Vestel/MB-serisi TV'nizin sabit yerel IP adresi (boşsa kumandadan *Ağda TV Ara* ile bulunabilir). |
| `VESTEL_KEEP_AWAKE` | `false` | İsteğe bağlı. Vestel TV otomatik uyku önleyici zamanlayıcısını başlangıçta etkinleştirir. |

### Adım 3: Üretim Sürümünü Derleyin
```powershell
npm run build
```

### Adım 4: Başlatma ve Durdurma Yöntemleri

Kullanım alışkanlığınıza ve işletim sisteminize göre aşağıdaki yöntemlerden birini seçebilirsiniz:

* **💻 Terminalden Başlatma (Windows, macOS, Linux):**
  ```bash
  # Derlenmiş üretim sunucusunu terminalde başlatır:
  npm start

  # Kod değişikliklerini anında yansıtan geliştirme (watch + HMR) modu:
  npm run dev
  ```
* **🟢 Windows Masaüstü Kısayolu / Sessiz Arka Plan Modu (Windows için Önerilen):**
  * **Başlatmak için:** `scripts/start-tv-background.vbs` dosyasına çift tıklayın (dilerseniz sağ tıklayıp *Masaüstüne kısayol oluştur* diyebilirsiniz). Siyah konsol penceresi açılmadan Node.js sunucusunu arka planda başlatır ve TV arayüzünü Chrome'da tam ekran açar.
  * **Durdurmak için:** Arka planda çalışan sunucuyu kapatmak istediğinizde `scripts/stop-tv.bat` dosyasını çalıştırmanız yeterlidir.
* **🔄 Windows Açılışında Otomatik Başlatma:**
  * **Etkinleştirmek için:** `scripts/install-startup.bat` dosyasını bir kez çalıştırın.
  * **İptal etmek için:** `scripts/uninstall-startup.bat` dosyasını çalıştırın.

---

## 📱 Telefondan Bağlanma Rehberi

Bilgisayarla telefonunuzun **aynı Wi-Fi ağına** bağlı olduğundan emin olun, ardından iki yöntemden birini kullanın:

### Yöntem 1: QR Kod ile Anında Bağlanma (En Kolay)
1. Bilgisayarda TV arayüzü (`http://localhost:3000/tv`) açıkken ekrandaki **QR kodu** telefonunuzun kamerasıyla (Android veya iPhone) okutun.
2. Açılan bağlantıya dokunduğunuzda kumanda anında karşınıza gelir.

### Yöntem 2: Yerel IP Adresi ile Bağlanma
1. Bilgisayarınızın yerel IPv4 adresini öğrenin (örneğin `192.168.1.106`):
   ```bash
   # Windows PowerShell:
   ipconfig | Select-String "IPv4"

   # macOS / Linux:
   ifconfig | grep "inet "   # veya: hostname -I
   ```
2. Telefon veya tablet tarayıcınızdan (Chrome, Safari, Firefox vb.) şu adresi açın:
   ```text
   http://<BILGISAYAR-IP-ADRESINIZ>:3000/remote
   ```
   *(Not: Mobil cihazlardan yalnızca `http://<BILGISAYAR-IP-ADRESINIZ>:3000` adresine girseniz bile sistem cihazınızı tanıyıp otomatik olarak `/remote` kumandasına yönlendirir.)*

> [!TIP]
> **Tam Ekran Uygulama Modu (PWA):**
> * **Android (Chrome):** Sağ üst **Menü (`⋮`) -> Ana ekrana ekle / Uygulamayı yükle** seçeneğini kullanın.
> * **iPhone / iPad (Safari):** Alt bardaki **Paylaş** simgesine dokunup **"Ana Ekrana Ekle"** seçeneğini kullanın.
> Böylece kumanda adres çubuğu olmadan tıpkı yerleşik bir mobil uygulama gibi tam ekran çalışır.

---

## 🧩 İsteğe Bağlı Eklentiler (Chrome Uzantısı & iOS Kestirmesi)

### 1. Chrome Uzantısı Kurulumu (`Smart TV Dizi Takipçisi`)
Dizi bölümlerini otomatik kaydetmek, Chrome `'dizi'` yer imleri klasörünü senkronize tutmak ve dizi sitelerindeki oynatıcı önü reklamları otomatik geçmek için:

1. Bilgisayarınızdaki Google Chrome adres çubuğuna `chrome://extensions` yazıp Enter'a basın.
2. Sağ üst köşedeki **Geliştirici modu (Developer mode)** anahtarını açın.
3. Sol üstteki **Paketlenmemiş öğe yükle (Load unpacked)** butonuna tıklayın ve proje içindeki `extension` klasörünü seçin.
4. Uzantı simgesini Chrome araç çubuğuna sabitleyin. Dilerseniz uzantı içindeki **⚙️ Ayarlar** menüsünden otomatik kayıt süresini, reklam geçme tercihlerini ve özel dizi sitelerini yönetebilirsiniz.

### 2. iOS "Paylaş -> TV'de Oynat" Kestirmesi (Shortcuts)
iPhone'da YouTube veya Safari'de gezinirken kumandayı açmadan tek dokunuşla videoyu TV'de başlatmak için:

1. iPhone'da **Kestirmeler (Shortcuts)** uygulamasını açıp yeni bir kestirme oluşturun ve adını **"TV'de Oynat"** yapın.
2. Kestirme ayarlarından (bilgi `ⓘ` simgesi) **"Paylaşım Sayfasında Göster" (Show in Share Sheet)** seçeneğini açın.
3. İşlem olarak **"URL İçeriğini Al" (Get Contents of URL)** ekleyin ve adres alanına aşağıdaki yapıyı girip sonuna değişken olarak **Kestirme Girişi (Shortcut Input)** ekleyin:
   ```text
   http://<BILGISAYAR-IP-ADRESINIZ>:3000/api/youtube/play?url=[Kestirme Girişi]
   ```
   *(İpucu: Kumandanın **YouTube** sekmesinin en altındaki kurulum kutusundan kendi IP adresinize göre hazır oluşturulmuş bağlantıyı tek dokunuşla kopyalayabilirsiniz.)*

---

## 📂 Proje Yapısı

```text
pc-smart-tv/
├── src/
│   ├── client/                  # React 19 + TypeScript Ön Yüz (Vite)
│   │   ├── tv/                  # 10-Foot TV Arayüzü (/tv) ve YouTube oynatıcı görünümü
│   │   ├── remote/              # Mobil Kumanda (/remote), 60 FPS Touchpad, TV/PC Ses & D-Pad
│   │   ├── hooks/               # WebSocket istemcisi ve tema yönetimi
│   │   └── utils/               # Uzamsal yön tuşu navigasyonu (Spatial Navigation)
│   ├── server/                  # Node.js + Express + WebSocket Arka Uç
│   │   ├── index.ts             # REST API, QR kod üretimi, iOS paylaşım ve statik sunucu
│   │   ├── wsHub.ts             # Gerçek zamanlı durum senkronizasyonu ve komut yönlendirme
│   │   ├── desktopLauncher.ts   # Kişisel Chrome profilini bozmadan tam ekran başlatıcı
│   │   ├── systemAudio.ts       # Windows CoreAudio COM ses kontrolü, mouse & klavye simülasyonu
│   │   ├── vestelTv.ts          # Vestel / MB-serisi Smart TV SSDP keşfi, UPnP ses ve sanal kumanda
│   │   ├── progress.ts          # Dizi izleme ilerlemesi (okuma, yazma, +1 bölüm artırma)
│   │   ├── bookmarks.ts         # Chrome/Edge 'dizi' yer imleri ayrıştırıcı ve afiş eşleştirici
│   │   ├── youtube.ts           # YouTube Data API v3 proxy, önbellek ve kota koruması
│   │   └── config.ts            # .env yapılandırması, LAN IP tespiti ve RFC1918 doğrulaması
│   ├── shared/                  # İstemci ve sunucu arası paylaşılan tipler ve mesaj doğrulayıcılar
│   └── tests/                   # Vitest birim ve entegrasyon testleri
├── extension/                   # Manifest V3 Chrome Uzantısı (Bölüm takipçisi & pre-roll reklam geçici)
├── scripts/                     # Windows arka plan başlatma, durdurma, başlangıç ve kalite betikleri
└── data/                        # Yerel dizi ilerlemesi (progress.json) ve TV ayarları (vestel-tv.json)
```

---

## 🔒 Güvenlik & Kişisel Chrome Profili Güvencesi

* **Kişisel Chrome Profili Koruması:** Sistem asla ayrı bir `--user-data-dir` profili açmaz ve açık Chrome pencerelerinizi zorla sonlandırmaz; mevcut oturumlarınız, şifreleriniz ve sekmeleriniz her zaman güvendedir.
* **Yalnızca Yerel Ağ (RFC1918):** Sunucu yalnızca ev ağınızdan (`192.168.x.x`, `10.x.x.x`, `172.16-31.x.x` ve `localhost`) gelen isteklere yanıt verir; dış internete kapalıdır.
* **Sıfır Sızıntı (Zero Leakage):** `.env` içindeki API anahtarları ve parolalar istemci koduna veya durum yanıtlarına asla aktarılmaz.
* **WebSocket & Komut Güvenliği:** Cross-Site WebSocket hijacking saldırılarına karşı sıkı `Origin` doğrulaması, maksimum **16 KB** mesaj boyutu sınırı, beyaz liste (whitelist) şema denetimi ve yalnızca güvenli `https://` URL açma kısıtlaması uygulanır.

### Windows Güvenlik Duvarı (Firewall) İzni
Telefonunuzdan bağlanırken sayfa zaman aşımına uğruyorsa, Windows Güvenlik Duvarı 3000 portunu engelliyor olabilir. **PowerShell'i Yönetici Olarak** açıp yerel ev ağı (`Private`) için bir defaya mahsus izin verin:
```powershell
New-NetFirewallRule -DisplayName "Smart TV Launcher (LAN TCP 3000)" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 3000 -Profile Private
```

---

## 🧪 Test ve Kalite Kontrolü

Kod tabanında bir değişiklik yaptığınızda tüm güvenlik, profil koruma, tip denetimi, birim testleri ve üretim derlemesini tek komutla doğrulayabilirsiniz:

```powershell
npm run review
```

`git push` öncesinde bu denetimin otomatik çalışması için Git kancasını (hook) bir kez kurabilirsiniz:
```powershell
npm run install-hooks
```

Bireysel kontroller için:
```powershell
npm test           # Vitest birim ve entegrasyon testlerini çalıştırır
npm run typecheck  # TypeScript tip kontrolünü çalıştırır
npm run build      # İstemci ve sunucu üretim paketlerini derler
```

---

## 🔧 Sorun Giderme

* **Telefon kumandaya bağlanamıyor:**
  1. Telefonunuzun hücresel veride değil, bilgisayarla **aynı Wi-Fi** ağında olduğundan emin olun (misafir Wi-Fi ağları cihazlar arası iletişimi izole edebilir).
  2. Bilgisayarda sunucunun çalıştığını kontrol edin (`http://localhost:3000/api/health` açılmalıdır).
  3. Yukarıdaki **Windows Güvenlik Duvarı İzni** komutunu yönetici PowerShell'de çalıştırın.
* **Kumandayı açtığımda bilgisayarda TV ekranı kendiliğinden açılmıyor:**
  * Bu, o sırada izlediğiniz bir videoyu bölmemek için varsayılan davranıştır (`AUTO_LAUNCH_TV=false`). Kumandanın sağ üstündeki **`🖥️`** butonuna dokunduğunuzda TV ekranı anında açılır. Her seferinde otomatik açılmasını isterseniz `.env` dosyasında `AUTO_LAUNCH_TV=true` yapıp sunucuyu yeniden başlatın.
* **Arka planda çalışan sunucuyu nasıl yeniden başlatırım veya kapatırım?**
  * Önce `scripts/stop-tv.bat` betiğini çalıştırarak mevcut sunucuyu durdurun, ardından `scripts/start-tv-background.vbs` ile yeniden başlatın (`npm run build` aldıktan sonra değişikliklerin yansıması için bu adımı uygulayın).
* **Dizi veya platform kartına tıkladığımda yeni sekme açılmıyor:**
  * Chrome'un `localhost` için açılır pencereleri (pop-up) engellemediğinden emin olun: `http://localhost:3000/tv` adresindeyken adres çubuğunun solundaki simgeye tıklayıp **Açılır pencereler ve yönlendirmeler -> İzin Ver** seçeneğini işaretleyin.
* **Vestel / Toshiba / Regal TV ağda bulunamıyor:**
  * Fiziksel televizyonunuzun *Ayarlar -> Ağ / Sistem -> Daha Fazla* menüsünden **"Sanal Kumanda" (Virtual Remote)** özelliğinin **Açık** olduğunu ve TV ile bilgisayarın aynı yerel ağda bulunduğunu doğrulayın; dilerseniz TV'nin IP adresini kumandanın ayarlar bölümünden manuel de girebilirsiniz.
* **YouTube "Gömülü olarak oynatılamıyor (Hata 101 / 150)" uyarısı:**
  * Bazı kanal sahipleri videoların başka sayfalara gömülmesini kısıtlar. Kumandada beliren **"YouTube Sekmesinde Aç"** butonuna dokunarak videoyu doğrudan tam ekran YouTube sekmesinde sorunsuz izleyebilirsiniz.
