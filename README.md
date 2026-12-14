# Mini Katalog

> **Teslim durumu:** Bu depoda şu anda README, Flutter yapılandırma dosyaları ve beş ekran görüntüsü bulunmaktadır. Flutter kaynak klasörleri (`lib/`, `assets/`, `test/`) ve `Mini_Katalog.html` çıktısı henüz depoya eklenmemiştir. Bu nedenle depo şu an tek başına derlenebilir/çalıştırılabilir tam proje değildir.

Flutter ile geliştirilmiş Türkçe bir teknoloji kataloğu. 20 ürünü inceleyebilir, kategoriye göre filtreleyebilir, favorilerine ekleyebilir ve sepeti düzenleyebilirsin. Sipariş onayı yalnızca simülasyondur. Uygulama ödeme bilgisi istemez ve sipariş göndermez.

## Ekran görüntüleri

### Ana sayfa

<img height="300" alt="Mini Katalog ana sayfa" src="https://github.com/user-attachments/assets/cbfbbc22-7293-4ca6-9130-b70c67da19b6" />

### Ürün listesi ve ürün detayı

<img height="300" alt="Ürün listesi" src="screenshots/products.webp" />

<img height="300" alt="Ürün detayı" src="screenshots/detail.webp" />

### Favoriler ve sepet

<img height="300" alt="Favoriler" src="screenshots/favorites.webp" />

<img height="300" alt="Sepet" src="screenshots/cart.webp" />

Ekran görüntüleri Flutter web sürümünden alınmıştır.

## Kurulum

Proje **Flutter 3.35.7 (stable)** ve **Dart 3.9.2** ile geliştirilmiştir. Flutter SDK dışında çalışma zamanı paketi kullanılmamıştır. Testler SDK ile gelen `flutter_test` paketini kullanır.

1. Flutter SDK'yı kur ve `flutter` komutunu PATH'e ekle. Dart SDK, Flutter ile birlikte gelir.
2. VS Code'da Flutter ve Dart eklentilerini kur. `pubspec.yaml` dosyasının bulunduğu proje klasörünü aç.
3. Android Studio'da Android SDK'yı kur. Device Manager'dan bir emülatör başlat veya USB hata ayıklaması açık bir Android cihaz bağla. iOS için macOS ve Xcode gerekir.
4. Proje dizininde aşağıdaki komutları sırayla çalıştır.

```sh
flutter doctor
flutter pub get
flutter devices
flutter run
```

Birden fazla hedef varsa terminalde çalıştırmak istediğin cihazı seç. Chrome üzerinde hızlı deneme için `flutter run -d chrome` komutunu kullanabilirsin.

### Test ve Android paketi

```sh
flutter analyze
flutter test
flutter build apk --debug
```

Deneme paketi `build/app/outputs/flutter-apk/app-debug.apk` konumuna yazılır. Mağaza dağıtımı için ayrı bir imzalama yapılandırması gerekir.

## Uygulamayı dene

1. Ana sayfada **Tümünü gör** seçeneğine dokun. **Telefon** kategorisinde “iPhone SE” ara. Aramada büyük-küçük harf ve Türkçe karakter farklılıkları tolere edilir.
2. Bir ürün kartına dokun. Açıklamayı ve teknik özellikleri incele. Kalp simgesiyle ürünü favorilerine ekle.
3. **Sepete ekle** düğmesine veya karttaki **+** simgesine dokun. Aynı ürünü tekrar eklediğinde sepette ikinci bir satır açılmaz, ürünün adedi artar.
4. Çanta simgesiyle sepeti aç. Adedi değiştirerek toplamı kontrol et. Çöp kutusu simgesi ürünün tüm adetlerini kaldırır.
5. **Siparişi tamamla** düğmesiyle onay penceresini aç. **Vazgeç** sepeti korur. **Onayla** sepeti temizler ve ana sayfaya döner.

Sepet ve favoriler bellekte tutulur. Uygulama tamamen kapatıldığında veya tarayıcı sayfası yenilendiğinde sıfırlanır.

## Kod yapısı

| Dosya veya klasör | Görevi |
| --- | --- |
| `lib/main.dart` | Yerel verilerin yüklenmesi, Material teması ve adlandırılmış rotalar |
| `lib/models/product.dart` | Ürün modeli, JSON dönüşümleri, arama ve USD biçimlendirmesi |
| `lib/models/store.dart` | ChangeNotifier ile sepet ve favori yönetimi |
| `lib/screens/` | Ana sayfa, ürün listesi, favoriler, ürün detayı ve sepet |
| `lib/widgets/catalog_ui.dart` | Arama alanı, GridView.builder, ürün kartları ve ortak düğmeler |
| `assets/products.json` | Çevrimdışı ürün verileri |
| `assets/images/` | Image.asset ile gösterilen ürün görselleri ve tanıtım bandı |
| `test/catalog_test.dart` | Veri tutarlılığı, filtreler, gezinme ve sepet testleri |

Kart seçildiğinde `Navigator.pushNamed` ile ürün nesnesi `arguments` parametresinde gönderilir. Detay rotası bu nesneyi `ModalRoute.of(context)` üzerinden alır. Sepette `ListView.builder` kullanılır. Arama ve sıralama ekrana özgü olduğu için `setState` ile yönetilir.

## Eğitim verileri

Ürün adları, USD fiyatları, teknik özellikler ve görseller [WANTAPI örnek kataloğundan](https://wantapi.com/products.php) alınmıştır. [Tanıtım bandı](https://wantapi.com/assets/banner.png) ürün listesinin sonunda yer alır. Kategoriler ve Türkçe açıklamalar uygulama için düzenlenmiştir. Veriler JSON ve görsel dosyaları halinde projeye eklenmiştir. Uygulama çalışma sırasında bu servise bağlanmaz.

Bu eğitim projesinin Apple ile bağlantısı yoktur. Ürün adları ve ticari markalar sahiplerine aittir. Örnek fiyat ve özellikler güncel satış bilgisi olarak kullanılmamalıdır.

Yazı tipi Flutter SDK ile gelen Roboto'dur. Lisans metni `assets/fonts/Roboto_LICENSE.txt` dosyasında yer alır.
