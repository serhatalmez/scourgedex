# Scourgedex takibi

Star Wars: Droid Tycoon için 101 Scourge droidlik takip sitesi. Düz HTML, CSS ve JavaScript; kurulum veya build yok.

## Dosyalar
- `public/index.html`: sayfanın tamamı (tasarım, droid listesi `N`, fusion tarifleri `REC`, ödül eşikleri `RW`, metinler `TXT`)
- `public/dark.webp`, `lit.webp`, `droids.webp`: 11 x 10 düzeninde droid görselleri (eksik, var, normal renk)
- `public/title.webp`, `vines.webp`, `smoke.webp`, `icon.png`: tema görselleri
- `vercel.json`: Vercel'e `public` klasörünü yayınlamasını söyler

## Dil
Varsayılan İngilizce. Sağ üstteki EN / TR düğmesi dili değiştirir ve seçimi hatırlar. Metinler `index.html` içindeki `TXT` nesnesinde.

## Parçalar sekmesi
İşaretlenmemiş fusion'lara gereken droidleri adetleriyle gösterir. Dokundukça adet azalır, sıfırlanınca kalkar. Bütün parçaları elde olan fusion'lar üstteki "Hazır fusion'lar" bölümünde çıkar. En az bir parçası olan fusion'lar en altta yüzdesiyle görünür. Bir fusion işaretlenince onun parçaları eldekilerden düşer, işaret kalkınca geri gelir. Yedek kodu parça adetlerini de taşır; eski kodlar çalışmaya devam eder.

## Scourge Prime sayacı
Her cuma, New York saatiyle 00:00'dan başlayıp 24 saat sürer; ziyaretçinin kendi saatine çevrilir. Kaynak: FOAD v1.37.3 yama notu (6 Kasım 2026 05:00 UTC - 7 Kasım 05:00 UTC). Oyun saati değişirse `index.html` içindeki `fri` fonksiyonunu güncelle.

## Vercel
Bu klasörde `npx vercel --prod` çalıştır ya da klasörü GitHub'a atıp Vercel'de içe aktar.

## Kayıt
İşaretler ziyaretçinin kendi tarayıcısında (localStorage) durur. Cihaz değiştirmek için sitedeki "Yedek" düğmesi kullanılır.

## Ziyaretçi sayısı
Vercel Web Analytics kullanılır (`/_vercel/insights/script.js`). Çalışması için Vercel panelinde projenin Analytics sayfasından Enable denmeli, sonra site yeniden yayınlanmalı.
