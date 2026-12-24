# Inazuma Eleven Türkçe Yama

Nintendo DS oyunu **Inazuma Eleven** (Japonya) için ticari olmayan, tam Türkçe hayran çevirisi. Doğrudan Japoncadan çevrildi.

**Sürüm:** v1.0.1, 24.12.2026

Bu depo **yalnızca yama dosyasını** içerir. Oyunun kendisi (ROM) yoktur ve paylaşılmaz. Yamayı kendi oyun kopyanıza uygulamanız gerekir.

| | |
|---|---|
| ![Inazuma Eleven: Endou: Hey! Hadi antrenman yapalım!](img/ekran-1.webp) | ![Inazuma Eleven: maçta Türkçe komutlar: Müdahale, Özel, Kayarak Müdahale](img/ekran-2.webp) |
| ![Inazuma Eleven: Kurimatsu: Futbol kulübündeyiz diye sadece futbol oynayacağız diye bir kural yok ya valla.](img/ekran-3.webp) | ![Inazuma Eleven: Türkçe ekipman menüsü](img/ekran-4.webp) |

## Uyumlu sürüm

| | |
|---|---|
| Oyun | Inazuma Eleven (Japan) |
| Oyun kodu | YEEJ |
| Dosya boyutu | 134.217.728 bayt (128 MB) |
| SHA-1 | `e74f1ccb2e948dea1f094a89df6247ce4fd631da` |

Yama **yalnızca bu sürümde** çalışır. Avrupa baskısı ve önceden değiştirilmiş kopyalar farklı dosyalardır, yama bunlara uygulanamaz.

Yamalandıktan sonra çıkan dosyanın SHA-1 değeri: `38dfe9d04cdda115770ae6849afb481cba0cf2bf`

## İndirme

[Releases](../../releases) sayfasından en son sürümü indirin ya da doğrudan [`patch/`](patch) klasöründeki `.xdelta` dosyasını alın.

## Nasıl uygulanır

### Tarayıcıdan (önerilen, program kurmadan)
1. https://tetsu859.com/inazuma-eleven/ adresini açın.
2. **Ayrıntılar** düğmesine basın (klavyede L).
3. **Tarayıcıda yamala** bölümünde **ROM'unu seç** ile kendi `Inazuma Eleven (Japan).nds` dosyanızı seçin.
4. Site ROM'u tanır: doğru sürümse yamalar; yanlış sürümse, başka bir oyunsa ya da zaten Türkçe sürümse bunu söyler ve yamalamaz.
5. **Yamalı ROM'u indir** düğmesine basın; dosya `Inazuma Eleven (TR).nds` adıyla iner. Site çıkan dosyanın SHA-1 değerini de denetler.

ROM'unuz cihazınızdan çıkmaz: yama tarayıcının içinde uygulanır, hiçbir sunucuya gönderilmez. Chromium tabanlı tarayıcıda denendi; Safari ve Firefox'ta denenmedi. Telefonda büyük oyunlarda bellek yetmeyebilir; o zaman aşağıdaki araçlardan birini kullanın.

### Başka araçlarla
- **Windows:** [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher) ile *Original file* olarak ROM'u, *XDelta patch* olarak yama dosyasını seçip **Apply patch**'e basın. Önce ROM'unuzun yedeğini alın.
- **Android:** UniPatcher uygulamasıyla ROM'u ve yama dosyasını seçip uygulayın.
- **Linux / macOS:** şu komutla:

```
xdelta3 -d -s "Inazuma Eleven (Japan).nds" "Inazuma Eleven TR v1.0.1.xdelta" "Inazuma Eleven (TR).nds"
```

## Neler çevrildi

- Bütün konuşmalar, menüler, maç yazıları, oyuncu, eşya ve hareket adları, blog yazıları
- Yazılı resimler: menü düğmeleri, başlıklar, hareket adları, öğretici sayfaları
- Ara sahne videolarındaki Japonca altyazıların yerine Türkçesi
- Oyuncu araması: liste Türkçe yazılan ada göre sıralı, süzme düğmeleri A-C, D-G, H, I-J, K, L-M, N-O, P-S, T, U-Z
- Ad girme ekranında Latin ve Türkçe harfler

Karakter adları Japonca sürümdeki gibi bırakıldı (Endou, Gouenji). Özel hareketlerin adları Türkçe.

## Nerede çalışır

| Ortam | Durum |
|---|---|
| melonDS çekirdeği (ekransız sınama aracımız) | denendi |
| melonDS (pencereli) | denenmedi |
| DeSmuME | denenmedi |
| Flaş kart | denenmedi |
| DSi | denenmedi |
| 3DS | denenmedi |

Tablo sitedeki Ayrıntılar penceresiyle aynıdır. "denenmedi" çalışmaz demek değil, bizim denemediğimiz demektir; denediyseniz [Issues](../../issues) bölümünden bildirin.

## Bilinen eksikler

- Sesler ve şarkılar özgündür, seslendirme yapılmadı. Açılış şarkısının altyazısı bilerek Japonca bırakıldı.
- Videoların görüntüsüne gömülü yazılar (kulüp ilanı, skor tahtası, logo) Japonca kalır.
- Birkaç öğretici sayfasının arka planında silik Japonca yazı kaldı.
- Nintendo Wi-Fi bağlantı ayarı ekranı Japonca kalır: oyunun değil, konsolun kendi aracıdır.
- Oyuncu aramasında bağlantı ya da özel yolla açılan 60 gizli oyuncu, kendi harf öbeğinin sonunda sırasız görünür.

## Test

Bütün konuşmalar oyunun kendi kutusunda tek tek açıldı; donma ya da bozuk yazı çıkmadı. Oyunda ayrıca açılış, kayıt ve ad girme, menüler, oyuncu albümü, dükkân, öğretici sayfaları, düello ödülü, seviye atlama, 11'e 11 maçın iki yarısı, galibiyet ve ödül ekranı, uzatmalar ve penaltılar görüldü.

Hikâye baştan sona oynanmadı. Oyun içinde henüz görülmeyenler: ikinci konsol isteyen ekranlar (takas, bağlantı lobisinin sonrası) ve indirme sunucusu isteyen sayfalar. Gerçek konsolda denenmedi. Bu sahnelerden gelen bildirimler özellikle değerli.

## Kayıt dosyası

Oyunun kendi kaydını kullanın; `.sav` dosyasının adı yamalı ROM'un adıyla aynı olmalı (ör. `Inazuma Eleven (TR).sav`). Japonca sürümün kaydıyla devam etmek denenmedi.

Emülatör kayıt anları (save state) sürümler arasında taşınmaz.

**Güncelleme:** Yeni sürümün tam yaması yine **temiz (orijinal) ROM'a** uygulanır, eski Türkçe ROM'a değil. Yamalayıcı hata verdiyse çıkan dosyayı silin, kullanmayın: hata verse bile yarım, bozuk bir dosya bırakabilir. Doğru sonucun SHA-1 değeri [Uyumlu sürüm](#uyumlu-sürüm) bölümünde ve `OKUBENI.txt` dosyasında yazar.

## Hata bildirimi

Yazım hatası, taşan ya da kesilen satır, Japonca kalan bir yer ya da donma görürseniz [Issues](../../issues) bölümüne ekran görüntüsüyle ve oyunun neresinde olduğunu (bölüm, yer, maç) belirterek yazın.

Bildirim formu yama sürümünü, nerede oynadığınızı (emülatör ya da konsol), oyunun neresinde olduğunu ve ne gördüğünüzü sorar.

## Sürüm notları

- **v1.0.1** (24.12.2026): okunmayan iki etiket yeniden çizildi
- **v1.0** (23.12.2026): ilk sürüm

Ayrıntılar [SURUM_NOTLARI.md](SURUM_NOTLARI.md) dosyasında.

## Yasal not

Bu ticari olmayan bir hayran çevirisidir. Inazuma Eleven LEVEL-5'e aittir. Bu depo oyun verisi içermez. Yama ve yamalı ROM satılamaz.

## Öbür çeviriler

Bütün yamalar, ekran görüntüleri ve tarayıcıda yamalama: **[https://tetsu859.com/](https://tetsu859.com/)**

| Oyun | Sürüm | Depo |
|---|---|---|
| Trace Memory | v1.0 | [trace-memory-tr](https://github.com/tetsu859/trace-memory-tr) |
| Professor Layton and the Curious Village | v1.1 | [professor-layton-tr](https://github.com/tetsu859/professor-layton-tr) |
| Tomodachi Collection | v1.1 | [tomodachi-collection-tr](https://github.com/tetsu859/tomodachi-collection-tr) |
| Hotel Dusk: Room 215 | v1.0 | [hotel-dusk-tr](https://github.com/tetsu859/hotel-dusk-tr) |
| Chrono Trigger | v0.9.1 (test sürümü) | [chrono-trigger-tr](https://github.com/tetsu859/chrono-trigger-tr) |
| Pokémon Black | v0.3.3 (beta) | [pokemon-black-tr](https://github.com/tetsu859/pokemon-black-tr) |
| Phoenix Wright: Ace Attorney | v0.4 (test sürümü) | [ace-attorney-tr](https://github.com/tetsu859/ace-attorney-tr) |
