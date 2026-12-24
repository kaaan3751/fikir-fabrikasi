# Fikir Fabrikası

Türkçe YouTube içerik planlayıcısı. `index.html` yerel demo olarak çalışır. Ortak, gerçek zamanlı yorumlar için isteğe bağlı Supabase Free bağlantısı gerekir; ücretli plan veya satın alma adımı yoktur.

## Özellikler

- Ekip büyüklüğü, bütçe, kamera imkânı ve içerik türüne göre filtreler; bir tür seçince ona ait alt dal filtresi açılır.
- Katalogda konsept türü ve alt dal filtresi vardır; bu sürüm 410 yeni konsept ve 53 vlog alt dalı ekler. Shorts kategorisi yoktur.
- Her fikirde adımlar, ekip görevi, açılış ve başlık taslakları, bütçe notu ve benzer YouTube araması bulunur.
- Dört tema, kart/tablo görünümü, yerel profil, fikir kaydetme, oy ve metin olarak çekim özeti vardır.
- Yorumlar backend bağlı değilken yalnızca yerel demo olarak görünür. Supabase yapılandırıldığında e-posta hesabı, ortak yorum listesi ve gerçek zamanlı güncelleme açılır.
- Kanalına yakın öneriler için YouTube Studio CSV’sini tarayıcı içinde analiz eder.
- Her fikir kartında, üç sık sorulan soru ve serbest yazı alanı olan bağlama duyarlı asistan penceresi açılır. Yanıtları fikir kartı, ekip / bütçe / ekipman ayarları ve içe aktarılan kanal CSV analiziyle eşleştirir. Mevcut sürüm yerel bir pilot; canlı üretken AI modeli bağlı değildir. Başlık ve görüntüleme sinyallerini kullanır. CSV sunucuya gönderilmez veya kalıcı kaydedilmez.

## Kanalını analiz etme

1. Sitedeki YouTube Studio bağlantısını aç.
2. Studio’da Analytics → Gelişmiş mod bölümüne gir.
3. İçerik raporunu seç; başlık sütunu, mümkünse Views / Görüntüleme sütunu görünür olsun.
4. Görünümü dışa aktar → CSV seçip dosyayı sitede CSV seç ile aç.
5. Site, içe aktardığın dosyanın başlıklarını ve görüntülemelerini bu tarayıcıda işler. Öneriler, yüksek görüntüleme alan videolardaki ortak konu kelimelerine ve katalog formatlarına göre sıralanır; izlenme garantisi vermez.

Resmî adımlar: [YouTube Studio’da gelişmiş Analytics raporlarını dışa aktarma](https://support.google.com/youtube/answer/9717005). Özel Analytics’e doğrudan API bağlantısı OAuth 2.0 izni ve ayrı uygulama kurulumu gerektirir; bu statik sürüm böyle bir erişim istemez.

## Yayınlama

GitHub Free, herkese açık bir depodan Pages sitesi yayınlamayı destekliyor.

1. GitHub’da herkese açık bir depo oluştur.
2. index.html dosyasını deponun ana dizinine yükle.
3. Settings → Pages → Build and deployment bölümünde Deploy from a branch, main ve /(root) seç.
4. Pages ekranında verilen adresi aç.

Güncel adımlar: [GitHub Pages hızlı başlangıç rehberi](https://docs.github.com/en/pages/quickstart).

## Gerçek zamanlı yorum bağlantısı

Adımları [Supabase kurulum notlarında](supabase/README.md) izle. SQL göçü `supabase/migrations/202612240001_comments.sql` içindedir. `supabase-config.js` dosyasına yalnızca proje URL'si ve public/anon key yazılır. Gizli `service_role` anahtarı web'e konmaz. Güvenlik kuralları yorum okumayı herkese açar, yazmayı giriş yapmış kullanıcılara sınırlar ve yorum sahibinin kimliğini doğrular.

Bu çalışma alanında Supabase hesabı/proje bağlantısı olmadığı için canlı yorum sunucusu henüz oluşturulmadı. Bağlantı bilgileri girilip dosya web adresinde yayınlanınca canlı mod etkinleşir. Free katmanın servis limitleri vardır ve ücretsiz projeler uzun süre kullanılmayınca duraklayabilir.

Hesapla giriş e-posta/şifre doğrulaması üzerinden Supabase Auth kullanır. Yeni hesaplar normal kullanıcıdır; istemciden yönetici rolü verilemez.

## Fiyat ve kaynak notu

Ücretsiz çekim örnekleri eldeki telefon/ekipman ve ücretsiz ya da izinli mekân varsayar. Ücretli örneklerde tedarikçilerin sayfalarında yayımlanan fiyatlar listelenir; şehir, tarih, vergi ve kiralama koşulları değişebileceğinden rezervasyondan önce kaynak sayfasından doğrula.

Format araştırması; [2025 Kültür ve Trendler Özeti](https://blog.youtube/culture-and-trends/end-of-year-summary-2025), [2025 içerik yönelimleri](https://blog.youtube/news-and-events/neal-mohan-cannes-2025), [YouTube’un video essay örnekleri](https://blog.youtube/culture-and-trends/the-joy-of-video-essays/), [katılımcı ve katmanlı içerik raporu](https://blog.youtube/culture-and-trends/next-gen-creativity/), [canlı yayın güncellemeleri](https://blog.youtube/news-and-events/live-updates/) ve [sanal içerik üreticileri raporundan](https://blog.youtube/culture-and-trends/youtube-culture-trends-report-virtual-creators/) esinlenir. Bu geniş, editoryal bir konsept kataloğudur; YouTube’da bugüne kadar yayımlanan her videonun eksiksiz taraması değildir.
