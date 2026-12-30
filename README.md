# KuponLab Flutter başlangıç projesi

Bu paket, KuponLab için Android/iOS Flutter başlangıç uygulamasıdır. `.github/workflows/android.yml` dosyası GitHub Actions üzerinde Android APK üretimini otomatikleştirir.

## Şu anda çalışanlar
- Ana sayfa ve örnek maç listesi
- Maç detay/analiz ekranı
- Kupon seçme ekranı
- Kuponu yerel prototip topluluk akışına ekleme
- Alt menü navigasyonu

## Önemli sınırlar
- Maçlar ve istatistikler demo verisidir; canlı fikstür değildir.
- Model puanları gerçek tahmin olasılığı veya başarı garantisi değildir.
- Kupon paylaşımları yalnızca uygulama belleğinde tutulur; uygulama kapanınca silinir.
- Gerçek kullanıcı hesabı, bulut veritabanı, moderasyon, canlı maç verisi ve AI servisi henüz bağlanmamıştır.
- Bu prototip bahis işlemi yapmaz, bahis kabul etmez ve bahis sitesine yönlendirme içermez.

## Telefonda APK üretme (bulut derleme)
1. ZIP'i telefonda çıkarın.
2. GitHub'da yeni, **Private** bir repository oluşturun (ör. `kuponlab`).
3. Çıkarılan klasörün içindeki tüm dosya ve klasörleri repository'nin köküne yükleyin. `.github/workflows/android.yml` dosyasını da yüklediğinizden emin olun.
4. GitHub repository'sinde **Actions** sekmesine girin.
5. **Build KuponLab Android APK** iş akışını seçip **Run workflow** düğmesine basın.
6. İşlem başarılı olunca çalıştırmanın **Artifacts** bölümünden `kuponlab-android-apk` dosyasını indirin. ZIP içindeki `app-release.apk` dosyasını Android'e kurun.

İlk yükleme için GitHub'da `Add file` → `Upload files` kullanabilirsiniz. Mobil görünümde bu seçenek görünmezse tarayıcı menüsünden **Masaüstü sitesi** seçeneğini açın.

## Yerel geliştirme
Flutter SDK kurulu bilgisayarda `flutter pub get` ve `flutter run` komutlarını kullanın.

## Gerçek ürüne geçiş için gerekenler
1. Firebase projesi ve Android/iOS uygulama kayıtları.
2. Firebase Authentication ile kullanıcı hesapları.
3. Firestore koleksiyonları ve güvenlik kuralları.
4. Lisanslı/uygun futbol veri sağlayıcısı ve API anahtarı.
5. Sunucu tarafında analiz servisi; API anahtarları mobil uygulama içine gömülmemeli.
6. Kupon gönderileri için raporlama, engelleme ve moderasyon.
7. Türkiye'de yayın/üyelik/iletişim özellikleri için hukuki uygunluk kontrolü.

Bu nedenle bu paket tek başına canlı çevrimiçi servis değildir; derlenebilir bir başlangıç arayüzü ve bulut APK derleme iş akışı sağlar.
