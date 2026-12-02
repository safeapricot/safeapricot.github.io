# DESIGN.md — safeapricot.com

> **Tactile Botanical Notebook** · Sıcak kâğıt dokusu, ağaç dalı süslemeleri, el yazısı tipografi ve yaşayan arkaplan telleri üzerine kurulu kişisel portfolyo tasarım sistemi.

---

## 1. Tasarım Kimliği ve Felsefe

- **Tema Adı:** Warm Botanical Paper & Furret Desk
- **Temel His:** Bir masanın (`--desk`) ortasına serilmiş, kenarları hafif dalgalı kesilmiş bir defter sayfası (`--paper`). Sert kurumsal UI yerine elle çizilmiş hissi veren net kenarlıklar, ofset gölgeler, ağaç dalı detayları ve etkileşimli arka plan telleri.
- **Hareket & Ses İlkesi:** Her etkileşim dokunsal ve hafif olmalıdır — butonlar hover'da `1–2px` yukarı kalkar, gölgesi kayısı (`--accent`) veya kürk (`--furret`) tonuna kayar; yan teller imleç hızına ve tuşlara göre gerçek zamanlı titreşip ses üretir.

---

## 2. Renk Paleti & Kullanım Oranı (`Palette Ratio`)

| Rol | Açık Mod (Light) | Koyu Mod (Dark) | Kullanım Oranı & Görev |
| :--- | :--- | :--- | :--- |
| **Masa Zemini (`--desk`)** | `#f2e8dc` | `#101010` | ~%30 · Orta kâğıt sütununun sağ ve solunda kalan dış alan |
| **Kâğıt Yüzeyi (`--paper`)** | `#fffcf7` | `#161616` | ~%50 · Ana içerik sütunu, kartlar, pop-up ve kontrol butonları |
| **Ana Mürekkep (`--ink`)** | `#2b2420` | `#f2f2f2` | ~%10 · Başlıklar, gövde metni |
| **Yumuşak Mürekkep (`--ink-soft`)** | `#6b5e55` | `#a0a0a0` | Alt başlıklar, ikincil bilgiler, tarih/süre metinleri |
| **Çizgi & Kontur (`--line`)** | `#2b2420` | `#dcdcdc` | Kart ve buton çerçeveleri, ofset gölgeler |
| **Kayısı Vurgu (`--accent`)** | `#e2925c` | `#e2925c` | ~%7 · Başlık alt çizgileri, kart gölgeleri, aktif durumlar, slider |
| **Koyu Kayısı (`--accent-dark`)** | `#c4763f` | `#f0a875` | Link metinleri, hover vurguları |
| **Yumuşak Kayısı (`--accent-soft`)** | `#f6dcc8` | `rgba(226, 146, 92, 0.18)` | Hover pill arka planları, `?` gizli kod butonu, aktif rozetler |
| **Furret Kahvesi (`--furret`)** | `#8c5e45` | `#c28e6e` | Hover kart gölgeleri, yılan oyunu kart gölgesi |
| **Ağaç Dalı (`--branch`)** | `#6b4c35` | `#8c6649` | Navbar alt dalı, kontrol buton çerçeve & sapları, avatar halkası |
| **Dal Kabuğu (`--branch-bark`)** | `#432e1e` | `#c29b7a` | Dal üzerindeki kesikli doku çizgisi |
| **Yaprak Yeşili (`--leaf`)** | `#4fa858` | `#5ec269` | Dal filizleri, link alt çizgi vurgusu, yılan gövdesi |
| **Canlılık Yeşili (`--green`)** | `#02be3d` | `#02be3d` | ~%3 · Çevrimiçi nokta ve `.hl` metin vurguları |
| **Arka Plan Telleri (`--wave-color`)** | `#e2925c` | `#915F4C` | Sağ ve soldaki 6+6 gitar teli |

**Özel Widget Tonları:**
- **Discord Marka:** `#5865f2` · **Spotify / Durum:** `#1db954` · **Status Noktaları:** Online `#23a55a`, Idle `#f0b232`, DnD `#f23f43`, Offline `#80848e`
- **OpenWidget Aktivite Renkleri:** Çalışma `#2EA043`, İş `#1D4ED8`, Oyun `#A78BFA`, PC Açık `#E2925C` tabanlı opaklık skalası

---

## 3. Tipografi & Ölçekler

- **El Yazısı / Başlık Fontu (`--font-hand`):** `'Patrick Hand', 'Comic Sans MS', cursive`
  - Kullanım: `h1`, `h2`, `h3`, navbar linkleri, butonlar, kart başlıkları, bildirim (toast) ve gizli kod baloncukları.
  - `.hello` (`h1`): `clamp(2.4rem, 6vw, 3.2rem)`, `line-height: 1.2`, `font-weight: 400`.
  - Bölüm başlıkları (`h2`): `2.05rem`, altında `3.5px` yüksekliğinde `--accent` çizgi.
- **Gövde / Okuma Fontu (`--font-body`):** `'Nunito', system-ui, -apple-system, 'Segoe UI', sans-serif`
  - Temel boyut: `1.08rem` (`17.28px`), `line-height: 1.75`.
  - Sosyal medya butonları ve sayısal veriler: `font-weight: 700`.

---

## 4. Form, Köşe & Derinlik Kuralları (`Tokens & Form`)

- **Merkez Sütun (`.paper`):** `width: min(960px, calc(100% - 40px))`, sağ ve sol kenarlarında `20px` genişliğinde tekrarlayan el çizimi dalgalı SVG kenar çizgisi.
- **Köşe Yuvarlaklıkları:**
  - Kartlar & pop-up'lar: `14px`–`16px`
  - Butonlar & ikon kutuları: `9px`–`10px`
  - Navbar kontrol düğmeleri (`.ctrl-btn`): Organik asimetrik radius `13px 11px 14px 10px` + alttaki dala bağlanan `::after` kavisli dal sapı
  - Avatarlar, baloncuklar (`.secret-bubble`) ve slider rayları: `50%` / `999px` (tam kapsül)
- **Katman ve Gölge Dili ("Hard-Offset Paper Shadow"):**
  - Standart kartlar: `border: 2px solid var(--line); box-shadow: 4px 4px 0 var(--accent);`
  - Kart hover: `transform: translateY(-2px); box-shadow: 6px 6px 0 var(--furret);`
  - Butonlar: `border: 1.8px solid var(--line); box-shadow: 3px 3px 0 var(--line);` → hover'da `translate(-2px, -2px)` + `5px 5px 0 var(--accent)`
  - Yüzen pop-up / slider katmanları yalnızca hafif ambiyans gölgesiyle desteklenir (`0 6px 18px rgba(0, 0, 0, 0.14)`).

---

## 5. Temel Bileşenler

1. **Ağaç Dalı Navbar (`#siteNav`):** Yarı saydam `backdrop-filter: blur(10px)` kâğıt zemin; alt kenarında `vector-effect: non-scaling-stroke` SVG ağaç dalı ve 3 CSS yaprak filizi. Mobilde (`<= 680px`) aşağı kaydırırken akıllıca gizlenir, yukarı kaydırınca geri gelir.
2. **Etkileşimli 12 Tel & Müzik Sahnesi (`#bgWaves`):** Masaüstünde kâğıdın iki yanında `6 + 6` tel. Fare geçiş hızına ve klavyeye (`1..6`, `7..0, *, -`) duyarlı Web Audio sentez motoru (Varsayılan akustik + `10x` tekrarla açılan 12 ayrı çalgı + 3 turluk gidiş-geliş devam ettirme). `100` notaya ulaşılınca yan Polaroid çerçeveler fade olur ve altta tuş+nota rozetleri açılır.
3. **Furret Polaroid Çerçeveleri (`.furret-side`):** Kâğıt dışı alanlarda (`> 1280px`) yüzen 4 rastgele illüstrasyon, `±2.5°–3.5°` eğimli, hafif salınımlı (`@keyframes bob`).
4. **Sosyal Medya Dropdown & Touch Uyumu:** Çoklu hesap menüleri masaüstünde hover ile, dokunmatikte yalnızca `.open` sınıfıyla açılır; ikinci dokunuşta kapanır ve focus temizlenir.
5. **Canlı Durum & Gizli Özellikler:** Discord sunucu kartı, Lanyard Spotify/oyun kartı, `openwidget` koduyla açılan 52 haftalık aktivite ısı haritası (ve günlük kayıt pop-up'ı), `?` modalında gezinen bulunmuş kod baloncukları (`.secret-bubble`), ve gizli Yılan (`Snake`) mini oyunu.

---

## 6. Responsive Kırılım Noktaları

- `> 1280px`: Tam düzen — `960px` kâğıt + 4 Furret Polaroid çerçeve + 12 yan tel.
- `<= 1280px`: `.furret-side` gizlenir, yan teller dar ekrana kadar devam eder.
- `<= 1060px` *(veya yan boşluk `< 50px`)*: Yan teller çizilmez, navbar'daki ses kontrolü (`.sound-control`) gizlenir.
- `<= 680px`: `.paper` genişliği `calc(100% - 28px)`, `.nav-name` ve `#langBtn` gizlenir, navbar aşağı kaydırmada auto-hide olur, widget ızgarası tek sütuna iner.

---

## 7. Yapılacaklar & Kaçınılacaklar (`Do's & Don'ts`)

### Yapılacaklar
- Açık ve koyu temanın tamamında renkleri yalnızca CSS değişkenleri (`--paper`, `--ink`, `--accent`, `--branch`, `--line`) üzerinden tanımla.
- İlk yüklemede beyaz tema parlamasını (FOUC) önlemek için `data-theme` özniteliğini `<head>` içinde senkron ata; `background-color`/`color` geçişlerini sadece kullanıcı temayı değiştirdiğinde (`html.theme-ready`) aç.
- Yeni buton ve kartlarda `border: 1.8px–2px solid var(--line)` + sert ofset gölge dilini koru; kontrollere organik `--branch` dal çerçevesi uygula.
- Dokunmatik cihazlarda yapışkan hover olmaması için `:hover` kurallarını `@media (hover: hover) and (pointer: fine)` ile sınırla.
- `Patrick Hand` ile samimi başlık/etiketleri, `Nunito` ile uzun paragraf ve metrikleri ayır.

### Kaçınılacaklar
- Kesinlikle saf soğuk gri/mavi kurumsal Material gölgeler veya cam/neon gradient arka planlar kullanma.
- `#e2925c` veya `#02be3d` renklerini dev arka plan alanlarına doldurma — vurgu rengi sadece çerçeve gölgesi, rozet, alt çizgi ve aktif durumlara aittir.
- Sabit (sticky/fixed) dev header'lar kullanıp mobilde okuma alanını daraltma.
- `overflow-wrap` veya `min-width: 0` olmadan dar mobil grid hücrelerini taşırma.

---

## 8. AI İçin Tek Satırlık Stil Talimatı

> **TR Prompt:**
> *safeapricot DESIGN.md'ye uy: açık modda `#f2e8dc` masa üstü `#fffcf7` defter kâğıdı (koyu modda `#101010` / `#161616`), ana vurgu `#e2925c`, dal detayları `#6b4c35` + `#4fa858`, canlılık yeşili `#02be3d`; başlık ve butonlarda `Patrick Hand`, gövdede `Nunito` kullan; kartlara `2px solid var(--line)` çerçeve ve `4px 4px 0 var(--accent)` sert ofset gölge ver.*

> **EN Prompt:**
> *Follow safeapricot DESIGN.md: `#fffcf7` notebook paper over `#f2e8dc` warm desk (`#161616` / `#101010` in dark mode), primary accent `#e2925c`, botanical branch `#6b4c35` + leaf `#4fa858`, status highlight `#02be3d`; pair `Patrick Hand` headings/controls with `Nunito` body text; apply `2px solid var(--line)` borders and hard offset shadows (`4px 4px 0 var(--accent)`).*
