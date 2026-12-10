# El Hareketleriyle Mobil Nota Çalma Uygulaması
## İkinci Rapor — Proje Sonuç Raporu

Malatya Turgut Özal Üniversitesi  
Bilgisayar Mühendisliği Bölümü  
Mobil Programlama Dersi

**Takım üyeleri:** Ebubekir EKER, Efe Görkem ELİBOL  
**Danışman:** Dilber ÇETİNTAŞ  
**Rapor tarihi:** 10 Aralık 2026

[PAGEBREAK]

## Özet

Bu projede, Android telefonda el hareketleriyle akor çalan bir uygulama geliştirdik. Arayüzü Flutter, uygulamanın temel mantığını Dart ile yazdık. Telefonun ön kamerasından gelen görüntüdeki elleri MediaPipe ile takip ediyoruz. Her elin 21 noktası ekranda saydam noktalar olarak görünüyor.

İlk raporda yedi el pozunu Do, Re, Mi, Fa, Sol, La ve Si notalarıyla eşleştirmeyi planlamıştık. Uygulamayı geliştirirken bu sistemi akor çalacak şekilde değiştirdik: sol el akoru seçiyor, sağ el de akorun nasıl çalınacağını kontrol ediyor. Ses Android tarafında Kotlin ile çalışan bir sentezleyicide üretiliyor.

Kayıt düğmesine basıldığında telefonun kamera kareleri MP4’e yazılıyor. Aynı sırada uygulama sesi ve telefon mikrofonunun aldığı ortam sesi de kaydedilip videoya ekleniyor. Melodiler ayrıca Kayıtlarım bölümünde çalınabilsin diye telefonda tutuluyor. Projeye özel bir el görüntüsü eğitim kümesi hazırlamadık; MediaPipe’ın hazır modelini kullandık. El tanıma doğruluğu ve tepki süresi için sayısal ölçüm yapmadığımızdan raporda bu tür değerler yer almıyor.

## 1. Projenin amacı ve son hâli

Başlangıçta hedefimiz, telefon kamerasının gördüğü el pozlarını notalara çevirmekti. Sonunda Android’de çalışan bir Flutter uygulaması ortaya çıktı. Kullanıcı ellerini kameraya göstererek akor seçebiliyor, çalabiliyor ve performansını kaydedebiliyor.

Proje geliştikçe nota kontrolünü iki ele böldük. Sol el akor derecesini ve majör/minör seçimini yapıyor; sağ el akor biçimini, oktavı, ses düzeyini ve tınıyı değiştiriyor. Bu yüzden uygulama tek elle yedi notayı seçen bir sistem gibi çalışmıyor. Sesin başlaması için iki elin de algılanması gerekiyor.

## 2. Kullandığımız teknoloji ve çalışma şekli

Uygulamanın ekranlarını, kamera önizlemesini ve kayıt listesini Flutter ile hazırladık. El noktalarını yorumlama, nota seçimi ve ekran akışındaki uygulama mantığını Dart ile geliştirdik. Android’in sürekli ses üretimi, mikrofon kaydı ve MP4 oluşturma gibi işlerini Kotlin koduyla yaptık. Flutter ile Kotlin arasındaki bağlantı platform kanalları üzerinden sağlanıyor.

Kamera açıldığında görüntü kareleri el takip modülüne gönderiliyor. MediaPipe Hand Landmarker en fazla iki eli buluyor; her el için 21 nokta ve sol/sağ bilgisi sağlıyor [1][2]. Uygulama bu noktalara bakarak parmakların açık olup olmadığını ve bileğin yönünü belirliyor. Sonra bu değerler nota mantığına aktarılıyor.

Akor seçiminde sol elin parmak sayısı I–V derecelerini belirliyor. İşaret ve serçe parmak kombinasyonları VI ve VII derecelerini seçebiliyor. Sol bileğin eğimi akoru majör ya da minör yapıyor. Sağ elde açık parmak sayısı akor biçimini değiştiriyor: kök, çevrim, yedili veya gergin akor seçenekleri bulunuyor. Sağ başparmak oktavı aşağı alıyor; elin yüksekliği ses seviyesini, bilek eğimi ise filtre tonunu ayarlıyor.

## 3. Sesin üretilmesi ve kaydedilmesi

Canlı sesi Android tarafındaki AudioTrack sentezleyicisi üretiyor. Sentezleyici akordaki birden fazla frekansı aynı anda çalabiliyor. El hareket ettikçe frekans ve ses düzeyi bir anda değişmiyor; geçişler yumuşatılıyor. Bunu, notaların kesik ya da tıkırtılı duyulmasını azaltmak için kullandık [4].

Kayıtlarım bölümünde melodiyi dinlerken ses yeniden nota olaylarından oluşturulmuyor. Yeni kayıtlarda sentez sırasında alınan ses AAC dosyası olarak saklanıyor ve oynatma bu dosyadan yapılıyor. Nota olayları da veritabanında kalıyor. Daha eski kayıtlarda ses dosyası yoksa uygulama notaları sırayla yeniden çalabiliyor.

MP4 kaydı ekran görüntüsü almıyor; kameradan gelen gerçek görüntü karelerini kaydediyor. Kayıt sırasında el takibi çalışmaya devam ediyor. Uygulamanın sentez sesi ile mikrofonun aldığı ortam sesi birlikte karıştırılıp videonun ses parçasına ekleniyor. Video, telefondaki Filmler/Gesture Synth klasörüne kaydediliyor. Bu işlemlerde Android’in medya kodlama ve birleştirme araçlarından yararlanılıyor [4].

## 4. Veri kümesi ve kayıt veritabanı

MediaPipe’ın hazır el modelini kullandık; proje için ayrıca el fotoğrafları veya videoları toplayıp model eğitmedik. Uygulamadaki nota seçimi de öğrenilmiş bir sınıflandırıcıya dayanmıyor. El noktalarından parmak durumlarını çıkarıp önceden belirlenen kuralları uyguluyoruz [2].

assets/data/gesture_dataset.csv dosyasında yedi örnek hareket-nota eşlemesi bulunuyor. Bu dosya ilk prototip için hazırlanmış küçük bir listedir; eğitim için kullanılan görüntü veri kümesi değildir. Son akor mantığı bu CSV dosyasını eğitim verisi olarak kullanmıyor.

Kayıt bilgileri SQLite ile telefonda tutuluyor [3]. Veritabanında kayıt başlığı, oluşturulma zamanı, nota olayları ve sentez sesinin dosya yolu bulunuyor. Nota olaylarında akor adı, frekanslar, ses düzeyi, filtre bilgisi, başlangıç zamanı ve süre saklanıyor. Veritabanını güncellerken audio_path alanını ekledik; daha önce kaydedilmiş notaların korunması için yükseltme adımı da ekledik. Kayıt silinince ona bağlı ses dosyası da siliniyor.

## 5. Arayüz ve kullanım

Ana ekranda kamera görüntüsü ve el noktaları yer alıyor. Kayıt düğmesiyle video ve ses kaydı başlatılıp durduruluyor; Kayıtlarım bölümünden önceki melodiler dinlenebiliyor veya silinebiliyor. Kamerayı ve mikrofonu kullanabilmek için Android izinlerinin verilmesi gerekiyor.

Kullanırken sol ve sağ eli kamera alanında tutmak gerekiyor. Sol el akoru belirlerken sağ el çalma biçimini ve ses ayarlarını kontrol ediyor. İki elden biri görünmezse uygulama akor üretmiyor. Bu davranış, iki elin görevlerini birbirinden ayırmak için seçildi.

## 6. Denemeler ve gördüğümüz sınırlılıklar

Son sürüm için 1.0.7+8 release APK derlendi. Dart analizinde “No issues found” sonucu alındı. Uygulamayı farklı sürümlerde telefon üzerinde denerken el takibinin kayıt sırasında kaybolması, iki elin aynı işi yapması, sesin kesik duyulması ve Kayıtlarım bölümündeki oynatma sorunları fark edildi. Sonraki düzenlemelerde kayıt akışı, iki elin görev paylaşımı ve kayıt sesinin oynatılması üzerinde çalıştık.

Bu denemelerde el tanıma başarısını, ortalama tepki süresini veya FPS değerini ölçmedik. Farklı Android telefonları ve aydınlatma koşullarını kapsayan düzenli bir karşılaştırma da yapmadık. Bu nedenle uygulamanın her cihazda aynı şekilde çalıştığını söyleyemeyiz. Elin kameraya uzaklığı, parmakların birbirini kapatması ve ışık değişimleri takibi etkileyebilir.

Uygulama Android için hazırlandı; iOS sürümü bu çalışmanın içinde yer almıyor. Kayıtlar telefonda saklanıyor ve bulutla eşitlenmiyor. Uygulama kaldırılırsa uygulamanın özel alanındaki kayıtların silinmesi mümkündür.

## 7. Sonuç ve sonraki adımlar

Bu çalışmada Flutter ve Dart kullanarak el hareketleriyle kontrol edilen bir Android müzik uygulaması geliştirdik. Kamera görüntüsündeki iki eli MediaPipe ile takip ettik, el noktalarını akor kontrollerine bağladık ve Android’de sentetik ses ürettik. Kullanıcı hem melodisini uygulama içinde saklayabiliyor hem de kamera görüntüsüyle uygulama ve ortam sesini MP4 olarak kaydedebiliyor.

İlk raporda tek el pozlarından temel notalar üretmeyi planlamıştık. Geliştirme sonunda iki elin farklı görevler üstlendiği akor sistemine geçtik. Gelecekte daha fazla telefonda deneme yapmak, doğruluk ve tepki süresini ölçmek, farklı enstrüman sesleri eklemek ve kullanıcıya yeni akor ayarları sunmak mümkün. Bu ölçümler yapılmadan sistemin el takibi performansı hakkında sayısal bir sonuç çıkarmak doğru olmaz.

## Kaynaklar

[1] Flutter, “Take a picture using the camera,” https://docs.flutter.dev/cookbook/plugins/picture-using-camera (erişim: 10 Aralık 2026).

[2] Google AI Edge, “Hand Landmarker,” https://developers.google.com/edge/mediapipe/solutions/vision/hand_landmarker (erişim: 10 Aralık 2026).

[3] Tekartik, “sqflite,” https://pub.dev/packages/sqflite (erişim: 10 Aralık 2026).

[4] Android Developers, “MediaCodec,” https://developer.android.com/reference/android/media/MediaCodec (erişim: 10 Aralık 2026).

[5] Flutter Community, “audioplayers,” https://pub.dev/packages/audioplayers (erişim: 10 Aralık 2026).

## Ek: Kod dosyaları

- lib/screens/home_screen.dart: ana ekran, kayıt işlemleri ve kayıt listesi.
- lib/services/hand_tracker.dart: kamera karelerinin MediaPipe’a gönderilmesi ve el noktalarının alınması.
- lib/services/note_catalog.dart: el hareketlerinin akor ve ses kontrollerine çevrilmesi.
- lib/services/tone_player.dart: Flutter uygulaması ile Android ses motoru arasındaki bağlantı.
- android/app/src/main/kotlin/com/example/gesture_synth/MainActivity.kt: ses üretimi, mikrofon yakalama, AAC kodlama ve MP4 birleştirme.
- lib/services/local_database.dart: yerel SQLite kayıt işlemleri.
- lib/models/note_event.dart: nota ve kayıt veri yapıları.
- assets/data/gesture_dataset.csv: ilk prototipteki örnek nota-hareket listesi.
