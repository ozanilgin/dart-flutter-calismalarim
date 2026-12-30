# Dart & Flutter --- Konular 15, 16 ve 17

Kısa, örnek odaklı ders notu. Bu çalışma, paylaşılan **Flutter & Dart
Müfredatı** PDF dosyasındaki 15, 16 ve 17. bölümlere dayanır.

## İçindekiler

-   [15. State Management](#15-state-management)
-   [16. HTTP ve REST API](#16-http-ve-rest-api)
-   [17. Form ve Validation](#17-form-ve-validation)
-   [Konuların birlikte kullanımı](#konuların-birlikte-kullanımı)

## 15. State Management

State, uygulamanın o anki durumunu temsil eden veridir. Sayaç değeri,
oturum açmış kullanıcı veya ürün listesi örnek verilebilir. State
değiştiğinde arayüzün ilgili kısmı güncellenmelidir.

  -----------------------------------------------------------------------
  Yöntem                              Kısa açıklama
  ----------------------------------- -----------------------------------
  `setState`                          StatefulWidget içindeki yerel
                                      durumu günceller.

  `InheritedWidget`                   Widget ağacında alt widget'lara
                                      veri aktarır.

  `Provider` / `ChangeNotifier`       Paylaşılan state değişikliklerini
                                      dinleyen widget'lara bildirir.

  `Riverpod`                          State ve bağımlılıkları provider
                                      yapılarıyla yönetir.

  `Bloc` / `Cubit`                    İş mantığını arayüzden ayırarak
                                      yeni state üretir.
  -----------------------------------------------------------------------

### setState örneği

``` dart
int counter = 0;

void increase() {
  setState(() {
    counter++;
  });
}
```

`setState`, Flutter'a widget'ın yeni state'e göre yeniden oluşturulması
gerektiğini bildirir.

### ChangeNotifier örneği

``` dart
class CounterModel extends ChangeNotifier {
  int count = 0;

  void increase() {
    count++;
    notifyListeners();
  }
}
```

`notifyListeners()` değişikliği dinleyen widget'lara duyurur.

### Cubit örneği

``` dart
class CounterCubit extends Cubit<int> {
  CounterCubit() : super(0);

  void increase() => emit(state + 1);
}
```

Cubit, event sınıfları tanımlamadan metotlarla yeni state yayınlar.

## 16. HTTP ve REST API

API, yazılımların iletişim kurmasını sağlayan arayüzdür. Flutter
uygulaması istemci, backend ise sunucu tarafıdır. REST API'lerde
kaynaklara URL'ler ve HTTP metotları üzerinden erişilir.

  Metot      Görev
  ---------- ------------------------------------------
  `GET`      Veri getirir.
  `POST`     Yeni veri oluşturur veya işlem başlatır.
  `PUT`      Veriyi günceller.
  `DELETE`   Veriyi siler.

### GET örneği

``` dart
final response = await http.get(
  Uri.parse('https://api.example.com/products'),
);

if (response.statusCode == 200) {
  final data = jsonDecode(response.body);
}
```

`GET` sunucudan veri ister. `jsonDecode`, JSON metnini Dart veri
yapısına dönüştürür.

### POST örneği

``` dart
final response = await http.post(
  Uri.parse('https://api.example.com/users'),
  headers: {'Content-Type': 'application/json'},
  body: jsonEncode({
    'name': 'Ada',
    'email': 'ada@example.com',
  }),
);
```

POST isteği örnekte kullanıcı verisini JSON olarak sunucuya gönderir.
`api.example.com` temsili adrestir.

### JSON ve Model

``` dart
class User {
  final String name;
  User({required this.name});

  factory User.fromJson(Map<String, dynamic> json) {
    return User(name: json['name'] as String);
  }
}
```

`fromJson`, JSON verisinden Dart nesnesi oluşturur. Model sınıfları
veriyi düzenli kullanmayı sağlar.

**Diğer kavramlar** - `http`: Temel HTTP istekleri için paket. - `Dio`:
Zaman aşımı, dosya aktarımı ve interceptor gibi özellikler sunar. -
`Interceptor`: İstek/yanıt akışında ortak header veya hata işlemleri
yapabilir. - `FutureBuilder`: Asenkron işlemin bekleme, hata ve sonuç
durumlarına göre arayüz oluşturur.

## 17. Form ve Validation

Form, kullanıcıdan bilgi alır. Validation ise girilen bilgilerin
belirlenen kurallara uygunluğunu kontrol eder.

  Bileşen                     Görev
  --------------------------- ---------------------------------------------
  `Form`                      Birden fazla form alanını birlikte yönetir.
  `GlobalKey<FormState>`      Form durumuna erişir.
  `TextFormField`             Metin girişi alır.
  `DropdownButtonFormField`   Listeden seçim yaptırır.
  `DatePicker`                Takvimden tarih seçtirir.
  `Checkbox`                  Birden fazla bağımsız seçime izin verir.
  `Radio`                     Bir grup içinden tek seçim yaptırır.

### Validator örneği

``` dart
final formKey = GlobalKey<FormState>();

Form(
  key: formKey,
  child: TextFormField(
    decoration: const InputDecoration(labelText: 'E-posta'),
    validator: (value) {
      if (value == null || !value.contains('@')) {
        return 'Geçerli e-posta giriniz';
      }
      return null;
    },
  ),
);

// Gönderim sırasında:
if (formKey.currentState!.validate()) {
  // Form geçerli.
}
```

`validator` hata mesajı döndürür. `validate()` tüm alanları kontrol
eder.

**Örnek doğrulama kuralları** - E-posta: Boş olmamalı ve beklenen biçime
uymalı. - Telefon: Belirlenen ülke biçimi ve uzunluğa uymalı. - Şifre:
Örneğin en az 8 karakter olmalı.

> Güvenlik: İstemci tarafındaki doğrulama tek başına yeterli değildir.
> Backend de veriyi doğrulamalı; parolalar düz metin olarak
> saklanmamalıdır.

## Konuların birlikte kullanımı

Örnek kayıt akışı:

1.  Kullanıcı formu doldurur.
2.  Validation alanları kontrol eder.
3.  HTTP `POST` isteği bilgileri sunucuya gönderir.
4.  State Management yükleniyor, başarılı veya hatalı durumunu yönetir.
5.  Arayüz sonucu kullanıcıya gösterir.

``` dart
bool isLoading = false;

Future<void> submitForm() async {
  if (!formKey.currentState!.validate()) return;

  setState(() => isLoading = true);

  try {
    // API isteği burada yapılır.
  } finally {
    setState(() => isLoading = false);
  }
}
```

## Kaynakça

-   Paylaşılan **Flutter & Dart Müfredatı** PDF dosyası, sayfa 4
    (15--17. bölümler).
-   [Flutter State
    Management](https://docs.flutter.dev/data-and-backend/state-mgmt)
-   [Flutter Form
    Validation](https://docs.flutter.dev/cookbook/forms/validation)
-   [Dart Asynchronous Programming](https://dart.dev/language/async)
-   [http package](https://pub.dev/packages/http)
-   [Dio package](https://pub.dev/packages/dio)
-   [Provider](https://pub.dev/packages/provider)
-   [Riverpod](https://riverpod.dev/)
-   [Bloc](https://bloclibrary.dev/)
