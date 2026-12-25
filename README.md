# Ustatahir Konutları aidat sistemi

Site sakinleri kullanıcı adı ve şifreyle girip yalnızca kendi dairelerinin aidat durumunu, site giderlerinin özetini ve duyuruları görür. Yönetici hesabı bütün ekranlara (ödeme girişi, takip, giderler, raporlar, sakin hesapları) erişir.

- `index.html`: uygulamanın tamamı (GitHub Pages ile yayınlanır)
- `firestore.rules`: Firebase Firestore güvenlik kuralları. Kim neyi okuyup yazabilir, veritabanı bu dosyayla belirler; Firebase konsolunda Firestore → Kurallar bölümüne yapıştırılır.

Özellikler: ödeme/borç takibi, nakit tahsilat makbuzu (PDF), banka dökümünden ödeme eşleştirme, sakin ödeme bildirimi, arıza/talep takibi, anket, grup hesabı (birden çok daire), sözleşme/bakım hatırlatmaları, raporlar.

Veriler Firebase (ustatahir-pano projesi) üzerinde tutulur.

## Telefona kurulum ve karşılaştırma
- Uygulama olarak kurulabilir (PWA): Android'de "Ana ekrana ekle" düğmesi, iPhone'da Safari → Paylaş → Ana Ekrana Ekle.
- Ayarlar → "Geçen yılla karşılaştır": aynı döneme kadar tahsilat, gider ve gider kalemleri.
- Uygulama simgesi: MAP Software & Design logosu.

## Bütçe ve genel kurul
- Bütçe sekmesi: gider kalemleri, enflasyon / maaş artışı / yedek akçe / tahsilat oranı varsayımları, senaryolar, önerilen aidat, işletme projesi PDF. Kayıt: exp/butce-YYYY.
- Kurul sekmesi: toplantı planı ve gündem, çağrı metni (kopyala / WhatsApp / duyuru / PDF), yoklama ve vekâlet, kararlar, tutanak ve hazirun PDF, karar defteri. Kayıt: settings/main.kurul.
- Ayarlar → Detaylı rapor (Excel): 7 sayfalık rapor, tarayıcıda oluşturulur (lib/exceljs.min.js).
