# Anadolu Anatomisinde Bilinmezlikler — site dosyaları

Bu klasör sitenin tamamıdır. Kurulum, veritabanı ya da program gerekmez. Dosyalar olduğu gibi GitHub Pages'e ya da Vercel'e yüklenir.

## Klasörde ne var

| Dosya | Ne işe yarar |
|---|---|
| `index.html` | Ana sayfa: bölge paftası ve araştırma dosyalarının listesi |
| `hakkinda.html` | Serinin amacı ve çalışma ilkeleri |
| `arastirmalar/zeylan-dokuz-koy.html` | Dosya 1: 1930 harekât emrindeki dokuz köy, arazi haritasıyla |
| `arastirmalar/kafir-dervis.html` | Dosya 3: "Kafir Derviş" kimdi? Daraltılmış ama çözülmemiş soru |
| `arastirmalar/fatin-bey.html` | Dosya 4: Doktor Yüzbaşı Fatin Bey (1930, Malazgirt) |
| `arastirmalar/asur-yazitlari.html` | Dosya 5: Arzaşkun nerede? Asur ve Urartu yazıtlarında Süphan çevresi |
| `arastirmalar/suphan.html` | Dosya 6: Süphan son ne zaman patladı? |
| `arastirmalar/kancikli.html` | Dosya 7: Kancıklı Kalesi |
| `arastirmalar/sablon.html` | Yeni bir araştırma yazısı için boş şablon |
| `assets/zeylan-veri.js` | Dokuz köyün verisi (adlar, koordinatlar, kanıtlar). Harita ve tablolar buradan çizilir |
| `assets/site.css` | Tüm sitenin görünümü (renkler, yazı tipi) |
| `assets/vendor/leaflet/` | Harita kütüphanesi (Leaflet 1.9.4). Dokunma |
| `gorseller/` | Fotoğraflarını, belge taramalarını buraya koy |

## GitHub Pages'te yayına alma (bir kere yapılır, ~10 dakika)

1. **github.com**'da ücretsiz hesap aç. Kullanıcı adını iyi seç, çünkü site adresin `kullaniciadin.github.io` olacak.
2. Sağ üstteki **+** düğmesi → **New repository**.
   - Repository name: tam olarak `kullaniciadin.github.io` yaz (kendi kullanıcı adınla).
   - **Public** seçili olsun. **Create repository**'ye bas.
3. Açılan sayfada **uploading an existing file** bağlantısına tıkla.
4. Bu klasörün **içindeki her şeyi** (klasörün kendisini değil, içini) sürükleyip bırak. Alt klasörler de gelsin. **Commit changes**'e bas.
5. **Settings** → soldan **Pages** → *Build and deployment* altında Source: **Deploy from a branch**, Branch: **main**, klasör: **/ (root)** → **Save**.
6. 1-2 dakika sonra site `https://kullaniciadin.github.io` adresinde açılır.

Bundan sonra dosyaların GitHub hesabındadır; bilgisayara bir şey olsa da kaybolmaz.

## Vercel'de yayına alma (isteğe bağlı)

Önce yukarıdaki gibi GitHub'a yükle. Sonra **vercel.com** → GitHub ile giriş → **Add New → Project** → depoyu seç → ayarlara dokunmadan **Deploy**. Adres `proje-adi.vercel.app` olur. GitHub'da yaptığın her değişiklik Vercel'e kendiliğinden geçer.

## Siteyi güncelleme

- **Bir yazıyı düzeltmek:** GitHub'da dosyayı aç → kalem simgesi (Edit) → değiştir → **Commit changes**. Bir iki dakika içinde siteye yansır.
- **Köy bilgisi değiştirmek:** sadece `assets/zeylan-veri.js` dosyasını düzenle. Örneğin Kani eşleştirmesi kesinleşirse o satırdaki `c:"g"` yazısını `c:"k"` yap; harita, tablo ve etiket kendiliğinden "Kesin" olur.
- **Görsel eklemek:** `gorseller` klasörüne gir → **Add file → Upload files**.

## Yeni araştırma dosyası ekleme

1. `arastirmalar/sablon.html` dosyasının kopyasını al, yeni bir adla kaydet (Türkçe karakter ve boşluk kullanma, örnek: `malazgirt-savas-alani.html`).
2. Başlığı, metni, görselleri değiştir; dosyanın başındaki `noindex` satırını sil.
3. `index.html` içinde "Araştırma dosyaları" bölümündeki bir `<article class="file">` bloğunu kopyalayıp yeni dosyanın bağlantısını ve özetini yaz.

İstersen yeni araştırmanın notlarını Claude'a ver; sayfayı, haritasıyla birlikte hazırlatabilirsin.

## Ham malzemeyi ayrıca yedekle

Site sadece sonuçları gösterir. Kitap taramaları, PDF'ler, notlar ve harita dosyaları için Google Drive'da ayrı bir klasör tut. Hiçbir şeyi yalnızca ödünç bilgisayarda bırakma.

## Notlar

- Arazi haritası OpenTopoMap ve OpenStreetMap'ten gelir; ücretsizdir, alt köşedeki atıf yazısı kalmalıdır.
- Site adını değiştirmek istersen her `.html` dosyasında "Anadolu Anatomisinde Bilinmezlikler" yazan yerleri değiştir (GitHub'da her dosyada düzenle, ya da bilgisayarda bir metin editörüyle "tümünü değiştir").
