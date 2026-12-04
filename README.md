# MiMo Kontrol — Android kaynak projesi

MiMo dijital çerçevesini ev ağında doğrudan, ev dışındayken Firebase Realtime Database üzerinden kontrol eden Kotlin + Jetpack Compose Android uygulaması.

## Özellikler

- Otomatik bağlantı: önce yerel MiMo adresi, başarısızsa Firebase.
- Yerel, bulut veya otomatik bağlantı seçimi.
- Durum görüntüleme; önceki/sonraki, oynat/duraklat, sevgi, saat ve hava yenileme komutları.
- Not gösterme.
- Fotoğraf seçme, merkezden kare kırpma, 240×240 JPEG'e sıkıştırma ve yerel API ya da Firebase kuyruğuyla yükleme.
- Fotoğrafı gösterme, tek fotoğrafı silme ve albümü temizleme.
- Parlaklık, slayt aralığı, karışık sıra ve gece modu ayarları.
- Firebase URL ve çerçeve anahtarı Android Keystore tabanlı AES-GCM ile şifrelenerek saklanır.
- Firebase senkronizasyonu `/frames/{anahtar}/sync/<alan>.json` altındaki tekil alanları yazar; kardeş tokenları ezmez.

## Gereksinimler

- Android Studio (Gradle senkronizasyonu ve Android SDK yöneticisiyle).
- JDK 17 önerilir.
- Android SDK Platform 33 ve Build Tools 33.0.2.
- Hedef telefonda Android 8.0 (API 26) veya üstü.

## Derleme

1. Bu klasörü çıkarıp Android Studio'da **Open** ile açın.
2. İstenirse Android SDK Platform 33 ve Build Tools 33.0.2'yi yükleyip Gradle senkronizasyonunu tamamlayın.
3. Debug APK için terminalde:

   - Linux/macOS: `./gradlew :app:assembleDebug`
   - Windows: `gradlew.bat :app:assembleDebug`

4. APK: `app/build/outputs/apk/debug/app-debug.apk`.

Komut satırında `ANDROID_HOME`/`ANDROID_SDK_ROOT` Android SDK klasörüne ayarlı olmalıdır. Gradle Wrapper 7.6.4 proje paketine dahildir.

## GitHub Actions ile APK derleme

Projede `.github/workflows/build-android.yml` hazırdır. Kaynakları kendi GitHub deponuzun köküne gönderin; her `push` derlemeyi başlatır. Elle başlatmak için GitHub deposunda **Actions → Build MiMo Android APK → Run workflow** yolunu izleyin. İşlem yeşil tamamlanınca ilgili çalıştırmayı açıp **Artifacts → MiMo-debug-apk** dosyasını indirin. APK 14 gün saklanır.

Repo'ya ilk yükleme için yerel terminal örneği:

```sh
unzip MiMoAndroid-source.zip
cd MiMoAndroid
git init
git add .
git commit -m "Add MiMo Android app"
git branch -M main
git remote add origin https://github.com/USERNAME/REPOSITORY.git
git push -u origin main
```

`USERNAME/REPOSITORY` yerine kendi GitHub kullanıcı adınızı ve depo adınızı yazın.

## İlk bağlantı

- Yerel kullanımda telefon ile MiMo aynı Wi-Fi ağında olmalı. Varsayılan adres `http://cerceve.local`; mDNS çalışmıyorsa MiMo'nun IP adresini girin (ör. `http://192.168.1.50`).
- Uzaktan kullanımda Firebase Realtime Database HTTPS URL'sini ve firmware'de eşleştirilmiş 16–64 karakterlik frame key'i girin. Uygulama, firmware protokolündeki `/frames/{key}/status.json`, `/cmd.json`, `/sync/`, `/queue/` yollarını kullanır.
- Cihazın yerel HTTP API'si mevcut firmware tasarımı gereği kimlik doğrulamasızdır. MiMo'yu internete port-forward etmeyin; dışarıdan erişim için Firebase yolunu kullanın.

## Doğrulama sınırları

Kaynak proje `:app:assembleDebug` ile başarıyla derlenmiştir ve APK arşiv/imza kontrolünden geçmiştir. Gerçek Android telefonda, fiziksel MiMo cihazında ve kullanıcının Firebase veritabanında uçtan uca bağlantı testi yapılmamıştır. Firebase kuralları kullanıcının kendi RTDB yapılandırmasına bağlıdır.
