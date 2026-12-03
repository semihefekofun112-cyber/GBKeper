# GB Keeper – Android MVP

GB Keeper, Android öncelikli internet kota yönetimi projesidir. Bu klasör Android Studio'da açılabilecek Kotlin + Jetpack Compose kaynak projesini ve tarayıcıda açılabilen etkileşimli prototipi içerir.

## İçerik

- `app/`: Native Android uygulaması (Kotlin, Jetpack Compose)
- `prototype/index.html`: Telefonda veya bilgisayarda tarayıcıyla açılabilen, yerel olarak çalışan görsel/etkileşimli prototip

## Android uygulamasında bulunanlar

- Android `NetworkStatsManager` üzerinden mobil veri kullanımını okuma
- Kullanım erişimi izni için Android ayarlarına yönlendirme
- Aylık paket ve fatura yenilenme günü ayarı
- Günlük kota ve günlük kullanılmayan hakkı sonraki güne aktarma hesabı
- Devir birikimi için üst sınır
- Saatlik/günlük/haftalık/aylık süreli hediye internet kayıtları
- Günlük kullanımın %50, %80 ve %100 eşiklerinde bildirim
- Son 7 gün ve aylık kullanım ekranı
- Ayarların cihazda yerel saklanması
- WorkManager ile en az 15 dakikalık aralıkta arka plan kotası kontrolü (Android güç yönetimine bağlı olarak gecikebilir)
- Koyu ve açık tema

## Çalıştırma

1. Android Studio'da `GBKeeper` klasörünü aç.
2. Gradle senkronizasyonunu tamamla.
3. Android 8.0 (API 26) veya üzeri bir cihaz/emülatör bağla.
4. Uygulamayı çalıştır.
5. Uygulama içindeki **Kullanım erişimi ayarları** bağlantısından GB Keeper için kullanım erişimini aç.
6. Bildirim izni sorulursa kota uyarıları için izin ver.

`compileSdk 35`, Android Gradle Plugin `8.8.2` ve Kotlin `2.0.21` kullanılmıştır. Bu çalışma ortamında Android SDK ve Gradle kurulu olmadığı için burada APK derlemesi veya gerçek cihaz testi yapılamadı. Proje kaynakları Android Studio'da derlenmek üzere hazırlanmıştır; imzalı APK olarak sunulmuyor.

## Android'in gerçek teknik sınırları

**Mobil veriyi otomatik kapatma:** Android'in `TelephonyManager.setDataEnabled` metodu `MODIFY_PHONE_STATE` izni veya operatör ayrıcalığı ister. `MODIFY_PHONE_STATE` sıradan üçüncü taraf uygulamalara verilmeyen sistem seviyesinde bir izindir. Bu yüzden normal bir uygulama tüm Android telefonlarında mobil veriyi doğrudan kapatamaz. GB Keeper bu durumda Android'in veri kullanımı ayarlarına kısayol sunar; mobil verinin kapandığını iddia etmez.

**Arka plan kontrolü:** Worker 15 dakikalık periyodik çalışma ister. Android pil tasarrufu ve üretici yazılımı bu işi geciktirebilir. Bu sebeple kota uyarısı kesin zamanlı veya byte hassasiyetinde bir kesme garantisi değildir.

**Hediye internet:** Hediye paketleri miktar ve geçerlilik süresiyle cihazda ayrı saklanır. Operatörlerin ana paket ve hediye paket tüketim önceliği farklı olabilir. Android'in genel mobil veri sayacı bu ayrımı her operatörde uygulamaya sunmaz; bu sürüm hediye paketinin gerçek tüketimini doğrulamaz.

**Saatlik hak:** Süreli internet tanımı ve bitiş zamanı kaydedilir. Bu sürüm, operatör seviyesinde yalnızca o pakete ait veriyi ayırıp sürenin sonunda mobil bağlantıyı otomatik kesmez.

## Önemli dosyalar

- `MainActivity.kt`: Compose ekranları ve kullanıcı akışı
- `AppRepository.kt`: Yerel ayarlar, hediye kayıtları, NetworkStatsManager okuması, devir hesabı ve bildirim eşikleri
- `QuotaMonitorWorker.kt`: Arka plan kota kontrolü

## Resmî Android belgeleri

- [NetworkStatsManager](https://developer.android.com/reference/android/app/usage/NetworkStatsManager)
- [Android kullanım erişimi ayarı](https://developer.android.com/reference/android/provider/Settings#ACTION_USAGE_ACCESS_SETTINGS)
- [TelephonyManager.setDataEnabled izin şartı](https://developer.android.com/reference/android/telephony/TelephonyManager#setDataEnabled(boolean))
- [Android WorkManager](https://developer.android.com/develop/background-work/background-tasks/persistent/getting-started)
