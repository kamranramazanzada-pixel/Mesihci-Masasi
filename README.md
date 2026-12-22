# Mesihci Masası

Ekranın **sağ aşağı küncündə** açılan masaüstü iş masası. Balıq loqosu, pəncərə və masa
üzərindəki əşyalar interaktivdir. Sağdakı panel isə kompüterin canlı göstəricilərini göstərir:

| Xana | Nə göstərir |
|------|-------------|
| 1 ↑ | **Yükləmə** (upload) sürəti — Mb/s |
| 2 ↓ | **Endirmə** (download) sürəti — Mb/s |
| 3 | **CPU** yükü — % |
| 4 | **GPU** yükü — % |

1–2 (Şəbəkə) və 3–4 (Sistem) ayrı-ayrı qruplardır, hər qrupun öz seçimi var. Xanaya
klik edəndə aşağıda ətraflı panel açılır: cari dəyər, son 60 saniyənin qrafiki, pik,
orta və əlavə məlumat (interfeys / prosessor modeli / video kart).

## Çərçivə saatı və dünya saatı

Masa səhnəsinin yuxarı sol küncündəki ağ çərçivə (`data-id="frame"`, `src/index.html`)
sadəcə canlı saatdır: `SS:DD:ss` (`#clock-hm`, `#clock-sec`). Hər saniyənin əvvəlinə
uyğunlaşdırılmış dövrlə (`src/app.js` → `updateClock`, `scheduleClock`) yenilənir.

Çərçivəyə klik edəndə **Dünya saatı** paneli (`#clock-panel`, `src/clock.js`) açılır/bağlanır:

- Yuxarıda **Sizin saatınız** kartı: ölkə · şəhər, tarix/həftə günü, IANA qurşağı və
  canlı `SS:DD:ss`.
- Altında **bütün ölkələr** siyahısı (`src/world.js` → `window.WORLD_CLOCKS`, 223 şəhər,
  198 ölkə, IANA saat qurşaqları): ISO kod nişanı, ölkə, şəhər, yerli vaxt və tarix.
  Yerli saat qurşağına uyğun sətir vurğulanır. Vaxtlar `Intl.DateTimeFormat` ilə
  hesablanır, panel açıq olduqca hər saniyə yenilənir.
- Axtarış xanası ölkə, şəhər və ya kodu süzgərdən keçirir (Azərbaycan hərflərinə
  həssas deyil: `tokio`, `azerbaycan`). `Esc` və ya × düyməsi paneli bağlayır.
- Eyni anda yalnız bir panel açıqdır: ölçmə paneli, dünya saatı və ya İncil bir-birini
  avtomatik bağlayır (`window.MesihciClosePanels`, `src/app.js`).

## Hava durumu və Milad sayğacı

- **Pəncərə (şüşələr)** — cari hava durumunun canlı illüstrasiyasıdır: günəşli, qismən
  buludlu, buludlu, yağış, şimşəkli, küləkli (yarpaqlar uçur), qarlı, dumanlı və gecə
  variantları. Səhnə AccuWeather-in `phrase` mətninə və ikon koduna görə seçilir
  (`src/app.js` → `weatherSceneKey`, `WX_BUILDERS`), CSS ilə canlandırılır (yağış, qar,
  ulduzlar, ildırım, yarpaqlar, bulud axını, duman).
- **Ağ zolaq (pəncərənin altındakı panel)** — normalda **25 dekabra** (Milad bayramı,
  yerli gecə yarısı) qalan vaxtı göstərir: `MİLADA QƏDƏR` / `8 gün 19:24:05`. Dekabrın
  25-də `MİLAD BAYRAMI` / `Miladınız mübarək!` yazılır, sonra növbəti ilin 25 dekabrına
  sayılır. Zolağa klik edəndə **3 saniyə** cari hava (`BAKI · 9°C` / `Buludlu` + ikon)
  görünür, sonra yenidən sayğaca qayıdır.
- **Məlumat mənbəyi** — AccuWeather (`accuweather.com`). `main.js` əvvəlcə IP-yə görə
  təxmini şəhəri tapır (`ipwho.is`, ehtiyat `ip-api.com`), AccuWeather axtarışı ilə həmin
  şəhərin açarını (`key`) tapıb cari hava səhifəsini oxuyur; alınmasa Bakının açarına
  (`27103`) keçir. Nəticə `%APPDATA%\Mesihci Masası\weather-cache.json` faylında
  saxlanılır, hər 15 dəqiqədən bir (xəta olarsa 2 dəqiqədən bir) yenilənir və `weather`
  IPC kanalı ilə `src/app.js`-ə ötürülür. Şəbəkə sorğuları yalnız əsas prosesdə gedir,
  renderer-in CSP-si dəyişməz qalır.
- Pəncərəyə klik edəndə cari hava toast kimi göstərilir (şəhər, temperatur, təsvir,
  mənbə).

### Hava durumu API-si (`preload.js`)

```js
window.desktop.getWeather();      // Promise — son hava məlumatı (obyekt və ya null)
window.desktop.onWeather((w) => { // yenilənmələri dinlə
  // w = { city, temp, unit, phrase, iconCode, details[], updated }
});
```

## İncil — offline oxuyucu

Masa səhnəsindəki **qara üzlü, qızılı xaçlı kitab** (`data-id="book"`, `data-name="İncil"`)
klikləndə tam **offline** İncil / Müqəddəs Kitab oxuyucusu (`#bible`, `src/bible.js`) açılır.
İnternet lazım deyil: mətn layihənin içindədir (`src/bible-data.js`, ~4.3 MB).

- **Məzmun** — Azərbaycanca `Müqəddəs Kitab` (2008), 66 kitab (39 Əhdi-Ətiq + 27
  Əhdi-Cədid), 1189 fəsil, 31 072 ayə. Ayə nömrələri mənbədəki kimi saxlanılır.
- **Kitabxana** — başlıqdakı kitab düyməsi (`#bible-lib-btn`) və ya oxuyucudakı kitab adı
  (`#bible-book-btn`) ilə açılır: Əhdi-Ətiq / Əhdi-Cədid nişanları, kitab siyahısı, kitaba
  kliklə fəsillər şəbəkəsi, fəsil seçimi. Aşağıda nəşr və lisenziya qeydi var.
- **Oxuyucu** — perqament fonda ayə nömrələri ilə mətn, fəsil seçmə siyahısı, əvvəlki/növbəti
  fəsil düymələri (kitab sərhədində növbəti/əvvəlki kitaba keçir), `←`/`→` klavişləri,
  `Esc` ilə bağlama.
- **Axtarış** — böyüdücü düymə (`#bible-search-btn`) və ya `Ctrl+F` ilə açılan axtarış xanası:
  - **Misal ilə keçid**: `Yəhya 3:16`, `Zəbur 23`, `Yaradılış 1:1` — uyğun fəsil/ayə açılır,
    ayə vurğulanır və görünən yerə sürüşdürülür.
  - **Mətn axtarışı**: ən azı 2 hərf (məs. `sevgi`), Azərbaycan hərflərinə həssas deyil;
    nəticələr kitab fəsil:ayə başlığı və vurğulanmış söz ilə göstərilir (ilk 80 nəticə).
    Nəticəyə klik həmin ayəni açıb vurğulayır.
- **Yaddaş** — son oxunan yer (`bookId`, `chapterIdx`) `localStorage`-də
  (`mesihci.bible.place.v1`) saxlanılır; ilk açılışda Yəhya 3 göstərilir.
- **Mənbə və lisenziya** — eBible.org `azb` (Azərbaycanca, 2008), lisenziya
  **CC BY-NC-ND 4.0**, hüquq sahibi **Müqəddəs Kitab Şirkəti / Institute for Bible
  Translation**. Bu qeyd kitabxana görünüşündə də göstərilir. Mətn eBible.org
  `azb_vpl.zip` mənbəyindən (format: `KOD fəsil:ayə mətn`) `src/bible-data.js` faylına
  çevrilmişdir. Fayl ilk klikdə dinamik `<script src="bible-data.js">` ilə yüklənir
  (`script-src 'self'` CSP-si dəyişməz qalır).

## Fincan — yuxu rejimi

Masa səhnəsindəki **mavi fincan** (`data-id="cup"`, `data-name="Fincan"`) klikləndə kompüter
**yuxu rejiminə** keçir; əgər bu mümkün deyilsə, **hazırda bekletməyə** (hibernate) cəhd edilir:

- **Windows** — `power.ps1` (`SetSuspendState`): əvvəl `bHibernate = false` (yuxu), alınmasa
  `true` (hazırda bekletmə). Çağırış üçün `SeShutdownPrivilege` açılır. Nümunə rejimlər:
  `powershell -File power.ps1 -Action Auto|Sleep|Hibernate`; `-Action Check` yalnız
  skriptin/C# körpüsünün hazır olduğunu yoxlayır (kompüteri yatırmır).
- **macOS** — `pmset sleepnow`.
- **Linux** — sıra ilə `systemctl suspend`, `loginctl suspend`, `systemctl hibernate`.
- Renderer yalnız `preload.js` → `window.desktop.sleep()` IPC çağırışı edir
  (`system:suspend` kanalı, `main.js`). Klikdən sonra ~0.65 s «Komputer yuxu rejiminə
  keçir…» mesajı göstərilir; alınmasa səbəb toast kimi yazılır. Brauzer önizləməsində
  (`window.desktop` yoxdursa) yalnız «Yuxu rejimi yalnız masaüstü tətbiqdə işləyir»
  mesajı çıxır.

## Başlıqdakı musiqi idarəsi (mexaniki düymələr)

Pəncərə başlığında, adın sağında yerləşən panel (`#media-deck`, `src/media.js`,
`src/styles.css` → `.media-deck`, `.mkey`, `.media-rocker`) cari açıq mahnını idarə edir:

- **Əvvəlki / Oynat-Dayandır / Növbəti** — media düymələri (`Prev`, `PlayPause`, `Next`).
- **Səs rokkeri (+ / −)** — mexaniki iki pilləli səs düyməsi (`VolumeUp`, `VolumeDown`).

Düymələr basılanda `window.desktop.mediaKey(action)` (`media:key` IPC kanalı) çağırılır.
**Windows**-da `media.ps1` bir dəfə `-Server` rejimində işə düşür və `keybd_event` ilə
media/səs virtual düymələrini (`0xB0`–`0xB3`, `0xAE`/`0xAF`) göndərir — yəni klaviaturadakı
media və səs düymələri kimi aktiv mahnıya/sistem səsinə təsir edir. Hər səs klikində 2 pillə
(~4%) dəyişir. **macOS**-da Spotify/Music və `osascript` səsi, **Linux**-da `playerctl` /
`wpctl` / `pactl` / `amixer` istifadə olunur. Brauzer önizləməsində yalnız «Musiqi düymələri
yalnız masaüstü tətbiqdə işləyir» mesajı çıxır. `media.ps1 -Check` yalnız C# körpüsünü
yoxlayır, `-Server` rejimi isə `stdin`-dən əmr oxuyur.

## Zibil qutusu — geri dönüşüm qutusunu boşaltmaq

Masa səhnesindəki **zibil qutusu** (`data-id="trash"`, `data-name="Geri dönüşüm qutusu"`)
Windows-un **Recycle Bin** nişanı ilə birləşdirilib: gümüşü qutunun üzərində mavi üç dönüş
oxu var (`src/index.html` → trash qrupu, `#gBin`, `#gBinLid`). Klikləndə əvvəlcə «Əminsən?»
təsdiq pəncərəsi açılır (`#confirm-modal`, `src/confirm.js` → `trash`): «Geri dönüşüm
qutusu boşaldılsın?» — **Hə** seçiləndə sistemin geri dönüşüm qutusu boşaldılır; **Yox**,
`Esc` və ya fon kliklənişi əməliyyatı ləğv edir. Standart fokus «Yox» üzərindədir.

- **Windows** — `recycle.ps1` (`SHEmptyRecycleBinW`, təsdiq/səs/irəliləyiş pəncərəsi olmadan).
  `powershell -File recycle.ps1 -Action Empty|Check`.
- **macOS** — `osascript` ilə Finder zibil qutusu boşaldılır.
- **Linux** — `gio trash --empty`.
- Renderer `window.desktop.emptyRecycleBin()` (`recycle:empty` IPC kanalı) çağırır; nəticə
  `{ ok: true }` və ya `{ ok: false, error }`. Brauzer önizləməsində «Geri dönüşüm qutusu
  yalnız masaüstü tətbiqdə boşaldıla bilər» mesajı çıxır.

## Rozetka — bütün açıq tablar və proqramlar

Masa ayağındakı **rozetka** (`data-id="outlet"`, `data-name="Rozetka"`) klikləndə əvvəlcə
«Əminsən?» təsdiq pəncərəsi açılır (`#confirm-modal`, `src/confirm.js` → `all`):
«Bütün açıq tablar və proqramlar bağlansın?» — **Hə** seçiləndə kompüterdəki bütün brauzer
tabları (brauzer pəncərələri bağlanmaqla) və bütün açıq proqramlar (pəncərələr) bağlanır.
**Yox**, `Esc` və ya fon kliklənişi ləğv edir. Standart fokus «Yox» üzərindədir.

- **Windows** — `programs.ps1`: görünən, başlıqlı bütün üst səviyyə pəncərələrə (brauzerlər
  və digər tətbiqlər də daxil) `WM_CLOSE` göndərilir (məcburi `taskkill` yoxdur — proqramlar
  öz qaydası ilə, yaddaşsız dəyişiklik soruşaraq bağlanır). Tapşırıq paneli/iş masası
  (`Shell_TrayWnd`, `Progman`, `WorkerW` və s.), sistem UI pəncərələri və tətbiqin özü
  (`-SelfPid`) istisnadır. Rejimlər:
  `powershell -File programs.ps1 -Action Close|List|Check [-SelfPid <pid>]`; `List` yalnız
  sayır, `Check` C# körpüsünü yoxlayır.
- **macOS** — `osascript` ilə `Finder`-dən başqa bütün görünən tətbiqlərə `quit`.
- **Linux** — `wmctrl -lp` siyahısındakı bütün pəncərələr `wmctrl -ic <id>` ilə bağlanır
  (tətbiqin öz pəncərəsi istisnadır).
- Renderer `window.desktop.closeAllPrograms()` (`programs:close` IPC kanalı) çağırır; nəticə
  `{ ok, closed }` və ya `{ ok: false, error }`. Heç bir proqram açıq deyilsə «Bağlanacaq
  açıq tab və ya proqram tapılmadı», xəta olarsa səbəb toast kimi göstərilir. Brauzer
  önizləməsində «Tabları və proqramları bağlamaq yalnız masaüstü tətbiqdə mümkündür» mesajı
  çıxır.

## Kitabxana — Google Maps, təqvim və mahnı səhifəsi

- **Qulaqlıq** (`data-id="headphones"`) — kliklə
  `https://songs.worshipleaderapp.com/k%C9%99d%C9%99rimd%C9%99-sevincims%C9%99n-i12990#songinfo?song_id=12990&set_id=`
  səhifəsi brauzerdə açılır.
- **Qlobus** (`data-id="globe"`) — kliklə `https://www.google.com/maps` brauzerdə açılır.
- **Telefonun ekranı** (`data-id="phone"`) — ekranda cari ayın günü yalnız rəqəmlə göstərilir
  (`#phone-date`, `src/app.js` → `updateClock`, gecə yarısı avtomatik yenilənir). Rəqəmə kliklə
  `https://calendar.google.com/` brauzerdə açılır.
- Xarici keçidlər `main.js` → `ALLOWED_LINKS` siyahısı ilə məhdudlaşdırılır; yalnız bu
  siyahıdakı ünvanlar `shell:open` vasitəsilə xarici brauzerdə açıla bilər.

## Yenilənmə paneli (başlığın sol sahəsi)

Başlıqdakı **loqo + «Mesihci Masası» adı** (`#update-trigger`, `.brand`) klikləndikdə
`#update-panel` (`src/update.js`, `updater.js`) açılır. Loqo şəkli dəyişməz qalır.
Panel yalnız tətbiqin içində işləyir: heç bir xarici səhifə və ya brauzer açılmır.

- **Mənbə linki** — `#up-source` xanasına yazılan link `Yadda saxla` ilə (və ya `Enter` /
  `Yoxla` / `Yenilə` zamanı avtomatik) `%APPDATA%\Mesihci Masası\update-config.json`
  faylında saxlanılır. Susmaya görə link:
  `https://github.com/kamranramazanzada-pixel/Mesihci-Masasi`.
- **Dəstəklənən linklər**:
  - **GitHub deposu** — əvvəlcə ən son **Release** əlavəsi (`.zip` / `.js` / `.json`;
    `Mesihci-Masasi.zip` portativ `Mesihci Masası v1.zip`-dən üstün tutulur),
    sonra kökdəki `update.json` manifesti (`{ "version", "notes", "file" və ya "url" }`),
    sonra kökdəki `Mesihci-Masasi.zip` / `update.zip` / `baza.zip` / `baza.js` /
    `bible-data.js` və ya `src/bible-data.js`, heç biri yoxdursa deponun zip arxivi
    (`zipball`) yüklənir. Depo boşdursa «Depo hələ boşdur…» mesajı göstərilir.
  - **Google Drive** — `https://drive.google.com/file/d/<ID>/view...` linki avtomatik
    birbaşa yükləmə linkinə çevrilir; böyük fayllar üçün virus skanı təsdiq səhifəsi
    (cookie + `confirm` formu) əsas prosesdə keçilir.
  - **Birbaşa link** — `https://.../fayl.zip`, `.js` və ya `.json`.
  - Yalnız `https://` qəbul olunur (`http://localhost` yalnız yerli sınaq üçün).
- **Yoxla** (`#up-check`) — mənbəi yoxlayır, versiya/qeydləri göstərir; fayl yoxdursa
  və ya 404-dürsə səbəbi yazır.
- **Yenilə** (`#up-start`) — əvvəlcə standart təsdiq pəncərəsi «Əminsən? Hə / Yox»
  açılır (fokus `Yox`-dadır, `Esc` ləğv edir). `Hə` seçiləndə yükləmə fonda başlayır,
  panel **0–100%** tərəqqini, yüklənən/toplam ölçünü və mərhələni göstərir:
  `Yüklənir…` (0–92%) → `Arxiv açılır…` (93%) → `Fayllar yenilənir…` (93–100%) → `100%`.
  `Dayandır` (`#up-cancel`) yükləməni ləğv edir. Panel bağlansa da yükləmə davam edir.
- **Tətbiq olunan paket**:
  - `.js` / `.json` (və ya arxivdə kökdə `baza.js` / `bible-data.js`) — yalnız baza:
    `window.BIBLE_DATA` yoxlanılır, JSON təhlükəsiz şəkildə yenidən yazılır və
    `src/bible-data.js` əvəzlənir. Sonra «İncili yenidən yüklə» düyməsi pəncərəni yeniləyir.
  - `.zip` — kökdə və ya bir üst qovluqda (`Mesihci-Masasi-main/` kimi) olan tətbiq
    faylları: `main.js`, `preload.js`, `updater.js`, `package.json`, `*.ps1`, `start.vbs`,
    `README.md` və `src/**`. `node_modules`, `.git`, `.tools`, `package-lock.json`
    toxunulmaz qalır. Zip `stored`/`deflate` açılır, `..` (zip-slip) yolları rədd edilir.
  - Hər yeniləmədən əvvəl mövcud fayllar `%APPDATA%\Mesihci Masası\updates\backup-<tarix>\`
    qovluğuna köçürülür (son 3 nüsxə saxlanılır). Baza xətası və ya zədəli fayl varsa,
    heç nə dəyişdirilmir.
  - Tətbiq kodu yeniləndikdən sonra «Tətbiqi yenidən başlat» (`app.relaunch()`) göstərilir.
- **Təhlükəsizlik** — bütün şəbəkə sorğuları və fayl yazma yalnız əsas prosesdə
  (`updater.js`) gedir; renderer CSP-si dəyişməzdir
  (`default-src 'self'; img-src 'self' data:; style-src 'self' 'unsafe-inline'; script-src 'self'`).
  Yükləmə 250 MB ilə məhdudlaşdırılır, `Accept-Encoding: identity` ilə bayt sayı dəqiq
  hesablanır.
- **IPC / körpü** (`preload.js`): `updateConfig()`, `setUpdateSource(source)`,
  `checkUpdate()`, `startUpdate()`, `cancelUpdate()`, `restartApp()`, `reloadWindow()`,
  `onUpdateProgress(cb)`; kanallar: `update:config`, `update:config-set`, `update:check`,
  `update:start`, `update:cancel`, `update:restart`, `update:progress`, `window:reload`.
- **Brauzer önizləməsi** — `window.desktop` olmadıqda panel saxta (stub) mənbə ilə
  `0% → 100%` simulyasiyasını göstərir, fayllara toxunmur.

### Depoya yenilənmə yerləşdirmək

Hazır paket: layihə qovluğundakı **`Mesihci-Masasi.zip`** faylını GitHub deposunun kökünə
yükləmək kifayətdir — panel onu avtomatik tapıb yükləyəcək.

1. **Ən sadə yol (baza):** GitHub deposunun kökünə `baza.js` faylını (`window.BIBLE_DATA=...;`
   formatında) yükləyin — panel onu avtomatik tapıb yükləyəcək.
2. **Tam tətbiq yenilənməsi:** layihə fayllarını (`main.js`, `preload.js`, `updater.js`,
   `src/`, `*.ps1` və s.) bir qovluğa yığıb `Mesihci-Masasi.zip` adı ilə deponun kökünə
   və ya Release əlavəsi kimi yükləyin.
3. **Manifest ilə:** kökdə `update.json` yerləşdirin:
   `{ "version": "0.2.0", "notes": "Yeni baza", "file": "Mesihci-Masasi.zip" }`.

## Portativ versiya (v1) və yüngülləşdirmə

- **Hazır exe:** `Mesihci Masası v1.exe` (64-bit Windows 10/11). Quraşdırma, Node.js,
  Python və ya əlavə proqram tələb etmir; bütün lazımlı fayllar exe ilə eyni qovluqdaki
  `resources\app` daxilindədir. Yalnız exe-ni tək kopyalamaq olmaz — bütün qovluğu (və ya
  `Mesihci Masası v1.zip` arxivini) köçürmək lazımdır.
- **Yüngülləşdirmə:** yalnız `en-US.pak` və `tr.pak` dil paketləri saxlanılır (qalan 53 dil
  paketi silinir, ~42 MB qənaət); `backgroundThrottling` açıqdır; pəncərə
  minimallaşdırılanda/gizlənəndə hava animasiyaları dayanır; göstəricilər `requestAnimationFrame`
  ilə kadr başına bir dəfə yenilənir; GPU göstəricisi 2 saniyədən bir oxunur; şəbəkə
  `netstat.exe` başlatmadan .NET `NetworkInterface` ilə ölçülür; ağır PowerShell/CIM
  sorğuları pəncərə göründükdən sonra fonda başlayır.
- **Donmanın qarşısı:** bütün şəbəkə/fayl əməliyyatları əsas prosesdə asinxron gedir,
  renderer yalnız hadisələri alır; `metrics.ps1` və media worker ayrı proseslərdə işləyir,
  xəta/zaman aşımı olduqda avtomatik bərpa olunur.
- **İstifadəçi məlumatları:** exe adı dəyişsə də, nişanlar/hava keşi/yenilənmə linki
  `%APPDATA%\Mesihci Masası` qovluğunda saxlanılır (`main.js` → `app.setPath("userData", ...)`).

## Başlatma

- Masaüstündəki **«Mesihci Masası»** qısayolu (tövsiyə olunur), və ya
- layihə qovluğundakı `start.vbs` faylı, və ya
- terminal: `.tools\node\npm.cmd start`
- portativ versiya: `Mesihci Masası v1\Mesihci Masası v1.exe`

Tətbiq birdən çox açılmır: ikinci dəfə başlatsanız, mövcud pəncərə ön plana gəlir.

### Portativ paketi yenidən yığmaq

1. `node_modules\electron\dist` qovluğunu boş qovluğa kopyalayın.
2. `electron.exe` faylının adını `Mesihci Masası v1.exe` kimi dəyişin.
3. `resources\app` qovluğuna `main.js`, `preload.js`, `updater.js`, `package.json`,
   `*.ps1`, `src\` və `README.md` fayllarını yerləşdirin; `resources\default_app.asar` faylını silin.
4. `locales` qovluğunda yalnız `en-US.pak` və `tr.pak` saxlayın.
5. İkon/versiya üçün `rcedit` ilə `--set-icon src\assets\icon.ico`, `--set-file-version 1.0.0.0`,
   `--set-product-version 1.0.0.0` və version string-lərini yazın.
6. Qovluğu `tar.exe -a -cf "Mesihci Masası v1.zip" -C <üst_qovluq> "Mesihci Masası v1"` ilə zip-ləyin.

## Fayl quruluşu

```
main.js            Electron əsas prosesi — pəncərə, sağ-aşağı mövqe, IPC, CPU ölçməsi, AccuWeather
updater.js         Yenilənmə mərkəzi — GitHub/Drive/link həlli, tərəqqili yükləmə, zip/baza tətbiqi, ehtiyat nüsxə
metrics.ps1        Canlı göstəricilər: şəbəkə (.NET NetworkInterface), GPU (WMI GPU Engine, 2 san.)
power.ps1          Windows yuxu / hazırda bekletmə (SetSuspendState) skripti
recycle.ps1        Windows geri dönüşüm qutusunu boşaltma (SHEmptyRecycleBinW) skripti
programs.ps1       Windows bütün açıq tabları və proqramları bağlama (WM_CLOSE) skripti
media.ps1          Windows mexaniki musiqi/səs düymələri (media + volume virtual düymələri, server rejimi)
preload.js         Renderer üçün təhlükəsiz körpü (close / minimize / pin / metrics / weather / sleep / openLink / openSpotify / closeAllPrograms / mediaKey / emptyRecycleBin / update* / onUpdateProgress)
start.vbs          Pəncərəsiz başlatma
src/index.html     Interfeys + masa səhnəsi (inline SVG) + göstərici panelləri + hava/sayğac zolağı
                   + dünya saatı paneli + İncil paneli + yenilənmə paneli
src/styles.css     Dizayn (şüşəvari kart, hover animasiyaları, hava səhnəsi, sayğac, saat, İncil, yenilənmə paneli)
src/app.js         Interfeys məntiqi (obyektlər, göstəricilər, qrafik, hava səhnələri, sayğac, saat, təqvim, panel koordinasiyası)
src/confirm.js     Təsdiq pəncərəsi («Əminsən? Hə / Yox») — geri dönüşüm qutusu, bütün açıq proqramlar, yenilənmə
src/media.js       Başlıqdakı mexaniki musiqi/səs düymələrinin məntiqi
src/update.js      Yenilənmə paneli məntiqi (link, yoxlama, 0–100% tərəqqi, ləğv, yenidən başlatma)
src/world.js       Dünya saatı məlumatı — 223 şəhər / 198 ölkə (window.WORLD_CLOCKS)
src/clock.js       Dünya saatı paneli məntiqi (yerli saat, siyahı, axtarış, canlı yenilənmə)
src/bible.js       Offline İncil oxuyucusu (kitabxana, fəsil, oxuyucu, axtarış, yaddaş)
src/bible-data.js  İncil mətni — 66 kitab, 1189 fəsil, 31 072 ayə (window.BIBLE_DATA, ~4.3 MB)
src/assets/logo.svg  Balıq loqosu (vektor)
src/assets/icon.ico  Tətbiq ikonu (16–256 px)
.tools/            Layihəyə daxil edilmiş Node.js (Electron üçün)
```

### Göstəricilər necə işləyir

- **CPU** — `main.js` `os.cpus()` fərqindən hər saniyə hesablanır (ümumi + nüvələr).
- **Şəbəkə** — `metrics.ps1` .NET `NetworkInterface` sayğaclarının fərqini götürür
  (`netstat.exe` başlatmır); nəticə `Mb/s` (mehabayt/s) kimi göstərilir. Yalnız real
  şəbəkə trafiki sayılır.
- **GPU** — WMI `Win32_PerfFormattedData_GPUPerformanceCounters_GPUEngine`; hər mühərrik
  tipi üzrə cəm hesablanıb ən böyüyü götürülür (Task Manager məntiqi kimi), 0–100%.
  Ağır CIM sorğusu olduğu üçün 2 saniyədən bir yenilənir, aralıqda keşlənmiş dəyər gedir.
- `metrics.ps1` JSON sətirləri ilə `main.js`-ə ötürülür, oradan `metrics` IPC kanalı ilə
  `src/app.js`-ə gəlir. Son 60 saniyə yaddaşda saxlanılır və qrafik ondan çəkilir.

## Pəncərə

`main.js` içində:

```js
const WIN_WIDTH = 660;
const WIN_HEIGHT = 710;
const MARGIN = 20; // ekran kənarından məsafə
```

Mövqe `screen.getPrimaryDisplay().workArea` əsasında hesablanır — taskbar nəzərə alınır.

## Masa obyektləri və funksiya əlavə etmək

Hər əşya `src/index.html` içində belə bir qrupdur:

```html
<g class="obj" data-id="book" data-name="İncil"> ... </g>
```

Mövcud `data-id`-lər: `window`, `frame`, `plaque`, `desk`, `monitor` (ağ zolaq — hava
zolağı), `radio`, `phone`, `headphones`, `book` (İncil), `globe`, `cup`, `outlet`, `trash`.

Artıq funksiyası olanlar: `frame` (kliklə dünya saatı paneli), `plaque` (kliklə
`https://kesfetaz.com/giris` linkini brauzerdə açır), `book` (kliklə offline İncil
oxuyucusu), `cup` (kliklə yuxu / hazırda bekletmə), `globe` (kliklə Google Maps),
`phone` (tarix rəqəmi; kliklə Google Calendar), `headphones` (kliklə mahnı səhifəsi),
`radio` (kliklə Spotify tətbiqi, yoxdursa brauzerdə open.spotify.com), `outlet` (təsdiqlə
bütün açıq tabları və proqramları bağlayır), `trash` (təsdiqlə geri dönüşüm qutusunu
boşaldır), `window` (hava toast-u) və `monitor` (kliklə 3 saniyəlik hava göstəricisi);
qalanları `desk:select` hadisəsi yayımlayır:

```js
document.addEventListener("desk:select", (e) => {
  const { id, name } = e.detail; // məsələn: id="book", name="Kitab"
  // burada obyektin əsl funksiyasını yazırıq
});
```

Klik `src/app.js` → `selectObject(el)` funksiyasına düşür.

Yeni əşya əlavə etmək üçün SVG-də `<g class="obj" data-id="..." data-name="...">` qrupuna
sarımaq kifayətdir — hover, fokus və klik avtomatik işləyəcək.
