# Otonom RC araç çalışma günlüğü | 30 Eylül – 17 Aralık 2026

**[SOHBETTEN KESİN]** Kullanıcı, ana günlüğün 9 Aralık’ta kaldığını ve 11 Aralık tarihli `134a43b` sonrasındaki değişiklikleri GitHub’a göndermediğini bildirdi.

## Okuma anahtarı

- **[SOHBETTEN KESİN]** Kullanıcının bu konuşmadaki beyanını, paylaştığı ekranı veya önceki özette ne yazıldığını belirtir.
- **[EMİN DEĞİLİM / DOĞRULANMALI]** Bu konuşmada doğrudan alınmış bir karar yoktur. Dayanak olarak belirtilen dosya, Git kaydı veya eski sohbet ile henüz bilinmeyen gerekçe ayrı değerlendirilmelidir. Göreli dosya yolları `machine learning` proje köküne göredir.

[EMİN DEĞİLİM / DOĞRULANMALI] Kaynak kısaltmaları bu projedeki `CALISMA_GUNLUGU_VE_DURUM.md` (ana günlük), `AGENT_OTONOM_RC_ARAC_PROJE_BAGLAMI.md` (proje bağlamı) ve `AKADEMIK_SUNUM_VE_DENEY_RAPORU.md` (akademik rapor) belgelerini ifade eder. Eski sohbet bağlantıları tarihsel kaynak olarak verilmiştir.

## 1. İlk araç araştırması

- **Tarih / Aşama** — [EMİN DEĞİLİM / DOĞRULANMALI] 30 Eylül 2026, [araç ve bütçe görüşmesi](https://chatgpt.com/c/6abc4c93-cf28-83eb-96ed-5fb3e1013022).
- **Karşılaşılan Sorun / Tetikleyici** — [EMİN DEĞİLİM / DOĞRULANMALI] Ders projesinde görüntüden öğrenilen kararların fiziksel bir araç üzerinde sınanması için uygun bir platform gerekiyordu.
- **Alınan Karar ve Yapılan Değişiklik** — [EMİN DEĞİLİM / DOĞRULANMALI] RC araç seçenekleri ve bütçe değerlendirildi.
- **Doğrulama / Sonuç** — [EMİN DEĞİLİM / DOĞRULANMALI] Bu görüşmede satın alma ve nihai maliyet teyit edilemiyor.
- **Raporda Vurgulanacak Nokta** — [EMİN DEĞİLİM / DOĞRULANMALI] İlk araştırma, fiziksel uygulama ile maliyet arasındaki seçimi belgeliyor.

## 2. Şasi, motorlar ve sistem şeması

- **Tarih / Aşama** — [EMİN DEĞİLİM / DOĞRULANMALI] 8–12 Ekim, parça araştırması ve 14 Ekim, Git deposunun açılışı.
- **Karşılaşılan Sorun / Tetikleyici** — [EMİN DEĞİLİM / DOĞRULANMALI] Şasiyle birlikte motorların elektronik kontrolünü de planlamak gerekiyordu.
- **Alınan Karar ve Yapılan Değişiklik** — [EMİN DEĞİLİM / DOĞRULANMALI] PWM, motor sürücüsü ve besleme seçenekleri incelendi. Git deposuna sistem blok şeması eklendi.
- **Doğrulama / Sonuç** — [EMİN DEĞİLİM / DOĞRULANMALI] 14 Ekim tarihli bfc2e9f–f0fdd6d kayıtlarında README ve system_block_diagram.png değişiklikleri izlenebiliyor. Parça sipariş tarihi bilinmiyor.
- **Raporda Vurgulanacak Nokta** — [EMİN DEĞİLİM / DOĞRULANMALI] İlk şema, daha sonraki donanım değişiklikleri için başlangıç noktası sağlıyor.

## 3. Ders kapsamı ve Jetson kurulumu

- **Tarih / Aşama** — [EMİN DEĞİLİM / DOĞRULANMALI] 21–24 Ekim, [proje hedefleri](https://chatgpt.com/c/6ad91d98-d3bc-83ed-a2ae-bfaaab180644) ve [kurulum](https://chatgpt.com/c/6adcdaa5-a6f0-83eb-a2c9-e20a9a839719).
- **Karşılaşılan Sorun / Tetikleyici** — [EMİN DEĞİLİM / DOĞRULANMALI] Kamera girişini ve modelleri taşıyabilecek araç üstü bir işlem ortamı gerekiyordu.
- **Alınan Karar ve Yapılan Değişiklik** — [EMİN DEĞİLİM / DOĞRULANMALI] Kocaeli Üniversitesi Makine Öğrenmesi dersi için yol takibi, trafik işareti algılama ve engelde durma hedefleri ele alındı. Jetson Orin Nano Super üzerinde SSD, Ubuntu ve CUDA ortamı hazırlandı.
- **Doğrulama / Sonuç** — [EMİN DEĞİLİM / DOĞRULANMALI] 24 Ekim sohbetinde USB kamera ve OpenCV denemeleri bildirildi. Bu aşamada otonom sürüş sonucu yok.
- **Raporda Vurgulanacak Nokta** — [EMİN DEĞİLİM / DOĞRULANMALI] İlk işlev testleri kameradan görüntü alma ve geliştirme ortamıyla sınırlıydı.

## 4. Algılama ve motor kontrolünün ayrılması

- **Tarih / Aşama** — [EMİN DEĞİLİM / DOĞRULANMALI] 25–26 Ekim, [ilk mimari plan](https://chatgpt.com/c/6ade7bb7-97d8-83eb-bf19-723abe709a04).
- **Karşılaşılan Sorun / Tetikleyici** — [EMİN DEĞİLİM / DOĞRULANMALI] Görüntüden hedef üretme ile motor komutları ve engel güvenliğinin görev paylaşımı belirlenmeliydi.
- **Alınan Karar ve Yapılan Değişiklik** — [EMİN DEĞİLİM / DOĞRULANMALI] Özgün verilerle sıfırdan iki CNN eğitilmesi önerildi. Jetson şerit hedefini ve işaretleri işleyecek, ESP32 USB üzerinden komut alacak ve engele karşı bağımsız duruş sağlayacaktı.
- **Doğrulama / Sonuç** — [EMİN DEĞİLİM / DOĞRULANMALI] İlk öneride HC-SR04 yer alıyordu. Sonraki kayıtlarda VL53L0X kullanıldı. Geçişin kesin günü ve nedeni bilinmiyor.
- **Raporda Vurgulanacak Nokta** — [EMİN DEĞİLİM / DOĞRULANMALI] İlk planda iki CNN görevi varken daha sonra DUR ve yaya geçidi için ayrı model dosyaları üretildi.

## 5. Pistin ve DUR levhasının ölçeği

- **Tarih / Aşama** — [EMİN DEĞİLİM / DOĞRULANMALI] 2 Kasım, [DUR boyutu](https://chatgpt.com/c/6ae8a4cc-9490-83ed-9658-7080715b2321) ve [pist çizimi](https://chatgpt.com/c/6ae8b6ec-4c58-83ed-9dec-4a789d793cb7).
- **Karşılaşılan Sorun / Tetikleyici** — [EMİN DEĞİLİM / DOĞRULANMALI] Kameranın görüş alanı ve aracın dönüş alanı, minyatür pistin tasarımını etkiliyordu.
- **Alınan Karar ve Yapılan Değişiklik** — [EMİN DEĞİLİM / DOĞRULANMALI] Viraj geometrisi ve levha boyutları tartışıldı.
- **Doğrulama / Sonuç** — [EMİN DEĞİLİM / DOĞRULANMALI] Uygulanan nihai ölçüler [JSON/KODDAN DOLDURULACAK].
- **Raporda Vurgulanacak Nokta** — [EMİN DEĞİLİM / DOĞRULANMALI] Pist ve işaret ölçeği, görüntüdeki hedefin boyutunu etkileyen deney koşullarıdır.

## 6. Kamera, CUDA ve seri bağlantı

- **Tarih / Aşama** — [EMİN DEĞİLİM / DOĞRULANMALI] 10 Kasım, [kamera görüşmesi](https://chatgpt.com/c/6af264ea-f634-83eb-9b19-572ccbd78b68) ve proje bağlamı §18.
- **Karşılaşılan Sorun / Tetikleyici** — [EMİN DEĞİLİM / DOĞRULANMALI] Kamera netliği değerlendirilirken /dev/ttyACM0 erişim izni de ilk seri bağlantıyı engelledi.
- **Alınan Karar ve Yapılan Değişiklik** — [EMİN DEĞİLİM / DOĞRULANMALI] Kameranın yaklaşık 40 cm sonrasındaki netliği incelendi. CUDA için y = 2x + 1 örneği denendi ve seri port izni düzenlendi.
- **Doğrulama / Sonuç** — [EMİN DEĞİLİM / DOĞRULANMALI] ESP32 durum satırında 19,9 cm, PWM 0 ve X yön komutu okundu. Bu tek gözlem sensör kalibrasyonu sağlamıyor.
- **Raporda Vurgulanacak Nokta** — [EMİN DEĞİLİM / DOĞRULANMALI] İlk haberleşme testi motorlar çalışmadan durum verisi alınabildiğini gösteriyor.

## 7. Hedef noktasıyla etiketleme

- **Tarih / Aşama** — [EMİN DEĞİLİM / DOĞRULANMALI] 14 Kasım, [etiketleme planı](https://chatgpt.com/c/6af3403f-00b0-83ed-a682-0a0f451789b1).
- **Karşılaşılan Sorun / Tetikleyici** — [EMİN DEĞİLİM / DOĞRULANMALI] Kamera görüntüsünden direksiyon hesabına aktarılabilecek bir eğitim hedefi gerekiyordu.
- **Alınan Karar ve Yapılan Değişiklik** — [EMİN DEĞİLİM / DOĞRULANMALI] Görüntüde ilerleme noktası elle seçilecek, x ve y koordinatları etiketler.csv dosyasına kaydedilecekti.
- **Doğrulama / Sonuç** — [EMİN DEĞİLİM / DOĞRULANMALI] 29 Kasım pilot envanteri bu yöntemin kullanıldığını kaydediyor. İlk etiketin oluşturulma günü bilinmiyor.
- **Raporda Vurgulanacak Nokta** — [EMİN DEĞİLİM / DOĞRULANMALI] Şerit takibi bu kararla iki koordinatın tahmin edildiği bir regresyon problemi olarak tanımlandı.

## 8. Montaj sorunları ve fiziksel pist

- **Tarih / Aşama** — [EMİN DEĞİLİM / DOĞRULANMALI] 27–28 Kasım, [motor denemesi](https://chatgpt.com/c/6b0a03d1-b3e8-83eb-ad43-8eb911a93222) ve proje bağlamı §18. Montaj notları 25 Ekim–28 Kasım aralığına yayılıyor.
- **Karşılaşılan Sorun / Tetikleyici** — [EMİN DEĞİLİM / DOĞRULANMALI] Karton ekleri yükseliyordu. W komutu işlenmesine rağmen tekerleklerin dönmediği ve VL53L0X ölçümlerinde Kod 4 görüldüğü bildirildi.
- **Alınan Karar ve Yapılan Değişiklik** — [EMİN DEĞİLİM / DOĞRULANMALI] ESP32-S3, L298N yön bağlantıları, MP1584 beslemesi ve Wi-Fi incelendi. Manuel yönlendirme ve veri toplama planlandı.
- **Doğrulama / Sonuç** — [EMİN DEĞİLİM / DOĞRULANMALI] Her arızanın kök nedeni ve çözüm günü ayrı ayrı doğrulanamadı. 30 Kasım c91c644 kaydı sensör ve motor kutuplarına ilişkin bir donanım yazılımı güncellemesi içeriyor.
- **Raporda Vurgulanacak Nokta** — [EMİN DEĞİLİM / DOĞRULANMALI] Pist ve aktüatör sorunları, model performansından ayrı incelenmelidir.

## 9. Pilot veri ve Deney 1–2

- **Tarih / Aşama** — [EMİN DEĞİLİM / DOĞRULANMALI] 29 Kasım, ana günlük §§2–4 ve akademik rapor §§1–3.
- **Karşılaşılan Sorun / Tetikleyici** — [EMİN DEĞİLİM / DOĞRULANMALI] Modelin yol üzerindeki hedefi ne kadar doğru tahmin ettiği ve giriş boyutuna duyarlılığı ölçülmek istendi.
- **Alınan Karar ve Yapılan Değişiklik** — [EMİN DEĞİLİM / DOĞRULANMALI] 13 oturumdaki 458 kare elle incelendi. 340 kare ok, 118 kare skip olarak işaretlendi. Oturum bazlı ayrım yapıldı ve 160×90 girişten 224×128 girişe geçildi.
- **Doğrulama / Sonuç** — [EMİN DEĞİLİM / DOĞRULANMALI] Aynı 58 test karesinde ortalama mutlak yatay hata (x MAE) 65,75’ten 39,28 piksele düştü. Azalma %40,3.
- **Raporda Vurgulanacak Nokta** — [EMİN DEĞİLİM / DOĞRULANMALI] Aynı test kareleri, iki çözünürlüğün karşılaştırılmasını kolaylaştırdı.

## 10. Deney 3 ve Jetson önizlemesi

- **Tarih / Aşama** — [EMİN DEĞİLİM / DOĞRULANMALI] 29 Kasım akşamı, akademik rapor §3 ve 50a0ba7–28e39bf kayıtları.
- **Karşılaşılan Sorun / Tetikleyici** — [EMİN DEĞİLİM / DOĞRULANMALI] ortaviraj ve virajsol başlangıcında tutarsız merkez etiketleri görüldü. Jetson tarafında WindowsPath ve CUDA uyumluluğu da sorun oldu.
- **Alınan Karar ve Yapılan Değişiklik** — [EMİN DEĞİLİM / DOĞRULANMALI] Etiketler gözden geçirilip model yeniden eğitildi. Motor komutu göndermeyen canlı önizlemeye uyumluluk düzeltmeleri, CSV telemetrisi ve örnek kare kaydı eklendi.
- **Doğrulama / Sonuç** — [EMİN DEĞİLİM / DOĞRULANMALI] İlk 107 ve düzeltilmiş 106 test karesinde x MAE sırasıyla 138,13 ve 79,60 piksel. Örnek ayrımı da değişti.
- **Raporda Vurgulanacak Nokta** — [EMİN DEĞİLİM / DOĞRULANMALI] Farkın tamamını etiket düzeltmesine bağlamak için ortak bir test kümesi gerekir.

## 11. Seri sürüş ve direksiyon salınımı

- **Tarih / Aşama** — [EMİN DEĞİLİM / DOĞRULANMALI] 30 Kasım, akademik rapor §5 ve Git kayıtları 3ce66f2–aeadf00.
- **Karşılaşılan Sorun / Tetikleyici** — [EMİN DEĞİLİM / DOĞRULANMALI] Virajda dönüş gücü, yön değişimlerinin sıklığı ve 2.000 mm üzerindeki sensör okumalarında hatalı durma incelendi.
- **Alınan Karar ve Yapılan Değişiklik** — [EMİN DEĞİLİM / DOĞRULANMALI] Seri PWM kontrolü, dış teker desteği, sensör düzeltmesi ve ESP32 bağlı değilken yalnızca kayıt seçeneği eklendi. Tahminler üstel hareketli ortalamayla (EMA) yumuşatıldı ve oransal-türevsel (PD) kontrol uygulandı.
- **Doğrulama / Sonuç** — [EMİN DEĞİLİM / DOĞRULANMALI] 13 sürüş oturumunda 17.510 kare incelendi. CPU ile uçtan uca 21,0–28,4 FPS kaydedildi. 193452 ve 200123 oturumlarında yön değişimi saniyede 2,11 ve 1,57 oldu.
- **Raporda Vurgulanacak Nokta** — [EMİN DEĞİLİM / DOĞRULANMALI] Birden fazla ayar aynı anda değiştiğinden iki sürüş arasındaki farkı yalnızca EMA’ya bağlamak mümkün değildir.

## 12. Deney 4–6 ve otomatik etiketlerin geri alınması

- **Tarih / Aşama** — [EMİN DEĞİLİM / DOĞRULANMALI] 30 Kasım akşamı, akademik rapor §3 ve 5c13ae0, def9cdc, c673781 kayıtları.
- **Karşılaşılan Sorun / Tetikleyici** — [EMİN DEĞİLİM / DOĞRULANMALI] Gece, viraj çıkışı ve viraj içi görüntülerinde genelleme sınanıyordu.
- **Alınan Karar ve Yapılan Değişiklik** — [EMİN DEĞİLİM / DOĞRULANMALI] Deney 4’te 933 geçerli örnek kullanıldı. Deney 5’te geometrik dönüşüm, gölge ve bölgesel maskeleme eklendi. Otomatik etiketli virajici2 sürümü geri alındı. Deney 6 elle etiketlenmiş 1.197 örnekle tekrar eğitildi.
- **Doğrulama / Sonuç** — [EMİN DEĞİLİM / DOĞRULANMALI] Aynı 141 karede Deney 4 ve 5 x MAE değerleri 90,09 ve 82,56 piksel. Deney 6’nın ayrı 184 karesinde x MAE 91,31 ve iki boyutlu Öklid hatasının medyanı 56,51 piksel.
- **Raporda Vurgulanacak Nokta** — [EMİN DEĞİLİM / DOĞRULANMALI] Etiketlerin elle yenilenmesi sürüm geçmişinde izlenebiliyor, ancak otomatik sürümün reddedilme ölçütü belirsiz.

## 13. Deney 7–8 ve geçersiz hedefler

- **Tarih / Aşama** — [EMİN DEĞİLİM / DOĞRULANMALI] 1 Aralık, akademik rapor §6 ve proje bağlamı §20.
- **Karşılaşılan Sorun / Tetikleyici** — [EMİN DEĞİLİM / DOĞRULANMALI] Deney 6 ile araç gerçek virajlarda dışarı taşıyordu. Bazı karelerde güvenilir hedef görünmüyordu.
- **Alınan Karar ve Yapılan Değişiklik** — [EMİN DEĞİLİM / DOĞRULANMALI] ok, no_target ve skip durumları ayrıldı. Ağ x ve y yanında hedef geçerliliği üretmeye başladı. PWM kalibrasyonu, durdurulmuş başlangıç ve ayrı video kayıt iş parçacığı eklendi.
- **Doğrulama / Sonuç** — [EMİN DEĞİLİM / DOĞRULANMALI] Deney 7’de 57 geçerli test karesinde x MAE 115,80 piksel, Deney 8’de 194 geçerli karede 111,14 piksel ölçüldü.
- **Raporda Vurgulanacak Nokta** — [EMİN DEĞİLİM / DOĞRULANMALI] Hedef bulunmayan kareleri tanımak, geçerli hedefin konumunu bulmaktan ayrı bir değerlendirme gerektiriyor.

## 14. Deney 9 ve yeni pist

- **Tarih / Aşama** — [EMİN DEĞİLİM / DOĞRULANMALI] 1 Aralık akşamı, [track_v2 planı](https://chatgpt.com/c/6b0dd342-23a8-83ed-9031-4f32eb7c44e1) ve akademik rapor §7.
- **Karşılaşılan Sorun / Tetikleyici** — [EMİN DEĞİLİM / DOĞRULANMALI] Aracın dönüş alanı ve mevcut viraj örnekleri gözden geçirildi.
- **Alınan Karar ve Yapılan Değişiklik** — [EMİN DEĞİLİM / DOĞRULANMALI] Virajlar genişletildi. İç, orta ve dış konumlardan çekim planlandı. Oturumlara pist, ışık ve kamera bilgisi ekleyen kayıt aracı hazırlandı.
- **Doğrulama / Sonuç** — [EMİN DEĞİLİM / DOĞRULANMALI] İlk track_v2 modelinde x MAE 111,03 piksel oldu.
- **Raporda Vurgulanacak Nokta** — [EMİN DEĞİLİM / DOĞRULANMALI] Pist geometrisindeki değişiklik, önceki pistin sonuçlarıyla doğrudan karşılaştırmayı sınırlar.

## 15. Deney 10–11 ve etiket denetimi

- **Tarih / Aşama** — [EMİN DEĞİLİM / DOĞRULANMALI] 2 Aralık, [etiket denetimi](https://chatgpt.com/c/6b0f40e8-6c00-83eb-b555-c1d9686acc50) ve akademik rapor §7.
- **Karşılaşılan Sorun / Tetikleyici** — [EMİN DEĞİLİM / DOĞRULANMALI] Yeni oturumlara uyum ve hedef koordinatlarındaki sıçramalar incelendi.
- **Alınan Karar ve Yapılan Değişiklik** — [EMİN DEĞİLİM / DOĞRULANMALI] Deney 10’da ilk ağırlıklardan devam edilerek yeni oturumun bir bölümüyle eski verilerin bir kısmı birlikte kullanıldı. Deney 11 için 1.600 kare yeniden etiketlendi.
- **Doğrulama / Sonuç** — [EMİN DEĞİLİM / DOĞRULANMALI] İki aşama arasında aynı testte x MAE 121,88’den 86,77 piksele düştü. Deney 11’de 191 geçerli test karesinde x MAE 67,19 ve medyan Öklid hatası 55,35 piksel oldu. Testte no_target bulunmadı.
- **Raporda Vurgulanacak Nokta** — [EMİN DEĞİLİM / DOĞRULANMALI] Geçersiz hedefi reddetme başarısı bu son testten hesaplanamaz.

## 16. Geçersiz tahminde durma

- **Tarih / Aşama** — [EMİN DEĞİLİM / DOĞRULANMALI] 2 Aralık, [iki sürüşün kayıt analizi](https://chatgpt.com/c/6b0f3a73-048c-83eb-b555-c1d9686acc50).
- **Karşılaşılan Sorun / Tetikleyici** — [EMİN DEĞİLİM / DOĞRULANMALI] target_valid=0 iken 62 hareket komutu bulundu.
- **Alınan Karar ve Yapılan Değişiklik** — [EMİN DEĞİLİM / DOĞRULANMALI] Bilgisayardaki sürümde ilk geçersiz tahminde X gönderilmesi ve art arda beş geçersiz tahminde kilitlenme ele alındı.
- **Doğrulama / Sonuç** — [EMİN DEĞİLİM / DOĞRULANMALI] Aynı sürümün o gün Jetson’a aktarıldığı teyit edilemedi.
- **Raporda Vurgulanacak Nokta** — [EMİN DEĞİLİM / DOĞRULANMALI] Üretilen hedefin geçerliliğiyle gönderilen motor komutu aynı zaman çizelgesinde denetlenmelidir.

## 17. Deney 12 ve engel eşiği

- **Tarih / Aşama** — [EMİN DEĞİLİM / DOĞRULANMALI] 3 Aralık, akademik rapor §7, [Jetson teşhisi](codex://threads/01a23cac-6fbe-7321-8eb7-ad3f432fc64b) ve 97b78a6.
- **Karşılaşılan Sorun / Tetikleyici** — [EMİN DEĞİLİM / DOĞRULANMALI] Karanlık ve belirsiz karelerin değerlendirmeyi etkileyip etkilemediği incelendi. Sol dönüşte durma ayrıca araştırıldı.
- **Alınan Karar ve Yapılan Değişiklik** — [EMİN DEĞİLİM / DOĞRULANMALI] Belirsiz kareler skip olarak ayrıldı. Deney 11 ve 12 aynı 188 geçerli karede sınandı. ESP32’de 35 cm yavaşlatması kaldırılıp duruş eşiği 20 cm yapıldı.
- **Doğrulama / Sonuç** — [EMİN DEĞİLİM / DOĞRULANMALI] Deney 11 ve 12 için x MAE 63,98 ve 89,77 piksel, medyan Öklid hatası 47,01 ve 72,77 piksel. Ayrı Jetson kaydında M,0,135 komutunu hedef kaybı ve duruş komutu izledi.
- **Raporda Vurgulanacak Nokta** — [EMİN DEĞİLİM / DOĞRULANMALI] Deney 11’in üstünlüğü ortak karelerdeki konum hatası için gösterildi.

## 18. KitKat ve ilk tam tur

- **Tarih / Aşama** — [EMİN DEĞİLİM / DOĞRULANMALI] 3–4 Aralık, [viraj görüşmesi](https://chatgpt.com/c/6b11992a-ee10-83ed-9cc1-c3f0f246e914), proje bağlamı §22 ve ana günlük §4.
- **Karşılaşılan Sorun / Tetikleyici** — [EMİN DEĞİLİM / DOĞRULANMALI] Elle dur-kalkla dönülebilen virajda sürekli sürüş dışarı taşıyordu. Dış teker PWM değerinin 200’den 110’a indirilmesi de yetersiz kaldı.
- **Alınan Karar ve Yapılan Değişiklik** — [EMİN DEĞİLİM / DOĞRULANMALI] Yeni kamera açısıyla KitKat verisi toplandı. 224×128 model eğitildi ve motor gücü tekrar ayarlandı.
- **Doğrulama / Sonuç** — [EMİN DEĞİLİM / DOĞRULANMALI] x MAE 56,33 piksel. 4 Aralık 04.07 kaydında ilk tam tur bildirildi. base_pwm=55 ile ilk hareket için hafifçe itmek gerekti.
- **Raporda Vurgulanacak Nokta** — [EMİN DEĞİLİM / DOĞRULANMALI] Tam tur ve yardımsız kalkış ayrı başarı ölçütleridir.

## 19. KitKat sürümleri, TensorRT ve SignCNN planı

- **Tarih / Aşama** — [EMİN DEĞİLİM / DOĞRULANMALI] 5 Aralık, proje bağlamı §23 ve [DUR kamerası görüşmesi](https://chatgpt.com/c/6b135e14-769c-83ea-a76a-368bea3c5009). [SOHBETTEN KESİN] Kullanıcı, [5 Aralık Antigravity görüşmesinin](conversation://0b6625ff-736d-4516-bd65-64110563c5d7) özetini paylaştı. [EMİN DEĞİLİM / DOĞRULANMALI] Özgün görüşme bağımsız olarak doğrulanmadı.
- **Karşılaşılan Sorun / Tetikleyici** — [EMİN DEĞİLİM / DOĞRULANMALI] Sürüş tutarlılığı, veri artırma ve trafik işaretlerinin görüntüdeki konumu değerlendirildi. [SOHBETTEN KESİN] Paylaşılan özete göre Jetson’daki PyTorch sürümü ile `sm_87` uyumsuzluğu nedeniyle çıkarım CPU’ya düşüyordu.
- **Alınan Karar ve Yapılan Değişiklik** — [EMİN DEĞİLİM / DOĞRULANMALI] KitKat v2, v3 ve v3.0.1 ham ve artırılmış sürümler karşılaştırıldı. Önce DUR ile boş pist, ardından yaya geçidi verisi ve kutu etiketleriyle sıfırdan SignCNN eğitimi planlandı. [SOHBETTEN KESİN] Antigravity özetine göre KitKat v3 ağırlıkları `.pt` biçiminden ONNX’e, ardından TensorRT `10.16.2.10` ile FP16 `.engine` dosyasına dönüştürülüp Jetson’a aktarıldı.
- **Doğrulama / Sonuç** — [EMİN DEĞİLİM / DOĞRULANMALI] experiments/lane_kitkat*/metrics.json dosyalarında medyan Öklid hataları sırasıyla 55,32, 67,64, 56,65 ve 76,17 piksel. jetson_auto_20261205_183051/telemetry.csv içinde 39.306 satırın 2.898’i RUNNING. [SOHBETTEN KESİN] Özette, `rc-web.service` üzerinde TensorRT motorunun etkinleştirildiği bildiriliyor. [EMİN DEĞİLİM / DOĞRULANMALI] 9 Aralık tarihli `experiments/sign_stop_v1/STOP_DENEY_RAPORU.md` önceki servisin `.engine` yüklediğini ve buna rağmen günlükte `Model yuklendi (cpu)` yazdığını kaydediyor. TensorRT ile fiziksel pist turu teyit edilmedi.
- **Raporda Vurgulanacak Nokta** — [EMİN DEĞİLİM / DOĞRULANMALI] Deney 5’te yararlı görünen veri artırma, KitKat v3.0.1’de daha düşük medyan hata sağlamadı.

## 20. DUR v1 ve iki modelli Jetson ölçümü

- **Tarih / Aşama** — [EMİN DEĞİLİM / DOĞRULANMALI] 9 Aralık, ana günlük §5 ve proje bağlamı §24. 6–8 Aralık için ayrı bir günlük kaydı doğrulanamadı. [SOHBETTEN KESİN] Kullanıcı [9 Aralık Antigravity görüşmesinin](conversation://1c1cba6b-26b9-4b53-8289-95697e6f755c) özetini aktardı. [EMİN DEĞİLİM / DOĞRULANMALI] Özgün görüşme bağımsız olarak doğrulanmadı. Teknik kaynak `experiments/sign_stop_v1/STOP_DENEY_RAPORU.md`.
- **Karşılaşılan Sorun / Tetikleyici** — [EMİN DEĞİLİM / DOĞRULANMALI] DUR algılamasının doğruluğu ve şerit takibiyle birlikte çalışmasının maliyeti ölçülmek istendi. Rapora göre FP16 doğruluk karşılaştırması henüz yapılmamıştı.
- **Alınan Karar ve Yapılan Değişiklik** — [EMİN DEĞİLİM / DOĞRULANMALI] 549 kare oturumlara göre ayrıldı. 384×216 SignCNN sıfırdan eğitildi. Şerit ve DUR modelleri için varsayılan çalıştırma biçimi PyTorch `cuda:0` FP32 olarak ayarlandı. Önce gözlem modu, 04.05 kaydında ise işaret algılandığında anında X komutu ve START sonrası 4 saniye koruma eklendi.
- **Doğrulama / Sonuç** — [EMİN DEĞİLİM / DOĞRULANMALI] Testte 50 doğru tespit ve 45 negatif karede sıfır yanlış alarm, AP50–95 0,8426. Motorlar kapalıyken 30 ısınma karesinin ardından 200 karede yalnız şerit 113,31 FPS, iki model eşzamanlı 43,04 FPS ve asenkron DUR gözlemiyle 95,86 FPS ölçüldü. Asenkron kontrol döngüsünün p95 süresi 12,39 ms ile nominal 30 FPS kameranın 33,3 ms kare bütçesinin altında kaldı.
- **Raporda Vurgulanacak Nokta** — [EMİN DEĞİLİM / DOĞRULANMALI] Bu ölçüm asenkron işleme için zaman payı bulunduğunu gösteriyor, ancak FP32 seçiminin nedenini ya da pistteki uçtan uca hızı tek başına kanıtlamıyor.

## 21. Yaya geçidi v1

- **Tarih / Aşama** — [EMİN DEĞİLİM / DOĞRULANMALI] 9 Aralık akşamı, [veri hazırlama görüşmesi](https://chatgpt.com/c/6b186f0d-abe4-83eb-bc66-6c8402f85b95) ve ana günlük §6.
- **Karşılaşılan Sorun / Tetikleyici** — [EMİN DEĞİLİM / DOĞRULANMALI] Uzak yaya geçitleri üst kenarda ince görünüyordu. Geniş kutularda birden fazla tespit oluşabiliyordu.
- **Alınan Karar ve Yapılan Değişiklik** — [EMİN DEĞİLİM / DOĞRULANMALI] Üst bölüm kırpılmadan 512×288 giriş seçildi. 515 kare eğitim, doğrulama ve test için 390, 47 ve 78 olarak ayrıldı. Doğrulamada NMS IoU ve güven eşikleri 0,20 seçildi.
- **Doğrulama / Sonuç** — [EMİN DEĞİLİM / DOĞRULANMALI] İlk sürümde 38 doğru, 8 yanlış tespit ve 12 kaçırma görüldü. 28 negatif karede yanlış alarm yoktu. Bilgisayarda gözlem bileşeninin ilk çalıştırma testi geçti.
- **Raporda Vurgulanacak Nokta** — [EMİN DEĞİLİM / DOĞRULANMALI] Pozitif görüntülerde fazladan üretilen kutular, boş pist yanlış alarm oranından ayrı izlenmelidir.

## 22. Jetson bağlantısında kesinti

- **Tarih / Aşama** — [EMİN DEĞİLİM / DOĞRULANMALI] 9 Aralık akşamı, yaya geçidi modelinin Jetson’a aktarılması.
- **Karşılaşılan Sorun / Tetikleyici** — [EMİN DEĞİLİM / DOĞRULANMALI] `CALISMA_GUNLUGU_VE_DURUM.md` son bölümünde SSH bağlantısının zaman aşımına uğradığı yazıyor.
- **Alınan Karar ve Yapılan Değişiklik** — [EMİN DEĞİLİM / DOĞRULANMALI] Yaya geçidi modelinin Jetson’a entegrasyonu ve şerit, DUR, yaya modellerinin birlikte ölçülmesi bekleyen işler arasında kaldı.
- **Doğrulama / Sonuç** — [EMİN DEĞİLİM / DOĞRULANMALI] Üç modelin birlikte çalıştığı Jetson ölçümü [JSON/KODDAN DOLDURULACAK].
- **Raporda Vurgulanacak Nokta** — [EMİN DEĞİLİM / DOĞRULANMALI] İki modelle ölçülen hız, üç modelin birlikte çalıştığı sisteme genellenemez.

## 23. Şerit modellerinin Git geçmişi

- **Tarih / Aşama** — [EMİN DEĞİLİM / DOĞRULANMALI] 11 Aralık toplu kaydı ve 5 Aralık tarihli önceki kayıt.
- **Karşılaşılan Sorun / Tetikleyici** — [SOHBETTEN KESİN] Kullanıcı, KitKat v3’ün sahada daha iyi çalıştığını ve bu nedenle v3’ü seçtiğini bildirdi. [EMİN DEĞİLİM / DOĞRULANMALI] Karşılaştırmanın günü ve sayısal ölçütleri belirtilmedi.
- **Alınan Karar ve Yapılan Değişiklik** — [EMİN DEĞİLİM / DOĞRULANMALI] `experiments/lane_kitkatv2_224x128/` önceki `eaac8a6` kaydında vardı. `experiments/lane_kitkatv3_224x128/` ilk kez [134a43b](https://github.com/apeacefulduck/ML-2026/commit/134a43bf1edd4b5fa2c89a9ac875ca571e1f667a) ile Git’e girdi.
- **Doğrulama / Sonuç** — [EMİN DEĞİLİM / DOĞRULANMALI] `AGENT_OTONOM_RC_ARAC_PROJE_BAGLAMI.md` içindeki 9 Aralık kaydında v3 zaten etkin görünüyor. Aynı koşullarda v2 ve v3 pist karşılaştırması [JSON/KODDAN DOLDURULACAK].
- **Raporda Vurgulanacak Nokta** — [EMİN DEĞİLİM / DOĞRULANMALI] 11 Aralık, v3 dosyalarının Git’e giriş tarihidir ve eğitim gününü tek başına göstermez.

## 24. Jetson web kontrolü ve isteğe bağlı TensorRT desteği

- **Tarih / Aşama** — [EMİN DEĞİLİM / DOĞRULANMALI] 11 Aralık, `134a43b` içinde görülen yardımcı araçlar.
- **Karşılaşılan Sorun / Tetikleyici** — [EMİN DEĞİLİM / DOĞRULANMALI] Önceki servisteki TensorRT kullanımının 11 Aralık’ta depoya giren web yapılandırmasından nasıl ayrıldığı incelendi.
- **Alınan Karar ve Yapılan Değişiklik** — [EMİN DEĞİLİM / DOĞRULANMALI] `tools/export_trt.py` ONNX üzerinden dönüştürme ve PyTorch çıktılarıyla karşılaştırma desteği içeriyor. Güncel `runtime/jetson/web_rc/lane_autonomous_web.py` içinde `--use-trt` yalnızca şerit modeli için isteğe bağlı.
- **Doğrulama / Sonuç** — [EMİN DEĞİLİM / DOĞRULANMALI] TensorRT motoru yüklenemezse uygulama PyTorch’a dönüyor. Depodaki `rc-web.service` dosyası `--use-trt` seçeneğini vermiyor. Güncel Jetson servisinin ek yapılandırması ayrıca kontrol edilmeli.
- **Raporda Vurgulanacak Nokta** — [EMİN DEĞİLİM / DOĞRULANMALI] Depodaki servis dosyası geçmişte Jetson’a uygulanmış ek ayarları tek başına göstermez.

## 25. Yaya geçidi videosu ve ikinci veri seti

- **Tarih / Aşama** — [EMİN DEĞİLİM / DOĞRULANMALI] 11 Aralık, [video incelemesi](codex://threads/01a261f9-d599-7bc1-9963-05a9f17ab6ea) ve [yeni karelerin kontrolü](codex://threads/01a26643-c20f-7220-9d06-edc090d472ec).
- **Karşılaşılan Sorun / Tetikleyici** — [EMİN DEĞİLİM / DOĞRULANMALI] `jetson_auto_20261211_005104_overlay.mp4` incelemesinde iki geçişte ilk algılama kutusu, işaretin görünmesinden 15 ve 8 kare sonra belirdi. 25 FPS kayıtta bunlar 0,60 ve 0,32 saniyeye karşılık geliyor.
- **Alınan Karar ve Yapılan Değişiklik** — [EMİN DEĞİLİM / DOĞRULANMALI] Eski görüşmede giriş karelerine ağırlık verilmesi önerildi. `data/crosswalk_v2_sessions/` altında dört yeni oturum var. Bu önerinin örnek seçimine nasıl uygulandığı bilinmiyor.
- **Doğrulama / Sonuç** — [EMİN DEĞİLİM / DOĞRULANMALI] Oturumların `annotations.json` kayıtlarında 81 karenin 62’si pozitif, 17’si negatif, 2’si etiketsiz. `data/crosswalk_ready_20261211/` içinde eğitim, doğrulama ve test için 444, 57 ve 93 kare bulunuyor. Toplam 515’ten 594’e çıktı.
- **Raporda Vurgulanacak Nokta** — [EMİN DEĞİLİM / DOĞRULANMALI] Videoda ilk kutunun görünme süresi, aracın algılamadan fiziksel duruşa kadar geçen süresini ölçmüyor.

## 26. Yaya geçidi v2 modelinin değerlendirilmesi

- **Tarih / Aşama** — [EMİN DEĞİLİM / DOĞRULANMALI] 11 Aralık akşamı, yerel Crosswalk v2 sonuçları.
- **Karşılaşılan Sorun / Tetikleyici** — [EMİN DEĞİLİM / DOĞRULANMALI] İlk sürümün testinde 12 hedef kaçırıldı. Bu sayının tek başına yeniden eğitim kararını belirlediği doğrulanmadı.
- **Alınan Karar ve Yapılan Değişiklik** — [EMİN DEĞİLİM / DOĞRULANMALI] İkinci modelin çıktıları `experiments/sign_crosswalk_v2/` ve `checkpoints/sign_crosswalk_v2_512x288_best.pt` altında kaydedildi.
- **Doğrulama / Sonuç** — [EMİN DEĞİLİM / DOĞRULANMALI] `experiments/sign_crosswalk_v1/` ve `experiments/sign_crosswalk_v2/` için kontrol edilecek kaynak `test_metrics.json` dosyalarıdır. v1 ve v2 için sırasıyla mAP50 0,7938 ve 0,8903, duyarlılık 0,7600 ve 0,6885. v2’de 42 doğru tespit, 3 yanlış tespit ve 19 kaçırma var. 32 negatif karede yanlış alarm yok. Üç yanlış kutu pozitif karelerde.
- **Raporda Vurgulanacak Nokta** — [EMİN DEĞİLİM / DOĞRULANMALI] Farklı test kümelerinde mAP50 yükselirken duyarlılığın düşmesi, aynı videoda erken algılama sorununun çözülüp çözülmediğini açık bırakıyor.

## 27. DUR v2 için yanıltıcı örnekler ve model testi

- **Tarih / Aşama** — [EMİN DEĞİLİM / DOĞRULANMALI] 17 Aralık, STOP v2 deney kaydı.
- **Karşılaşılan Sorun / Tetikleyici** — [SOHBETTEN KESİN] Kullanıcı, aracın sabit duran kırmızı sekizgen sahte levhayı DUR levhası olarak algıladığını bildirdi. STOP v2 için bu hatayı azaltmak amacıyla yanıltıcı negatif örnekler toplandı. [EMİN DEĞİLİM / DOĞRULANMALI] Yanlış algılamanın gerçekleştiği gün belirtilmedi.
- **Alınan Karar ve Yapılan Değişiklik** — [EMİN DEĞİLİM / DOĞRULANMALI] `data/stop_v2_hard_negatives/raw/` altında 204 görüntünün 203’ü negatif, biri `skip`. `data/STOP_v2/manifest.csv` içinde 192 yeni negatif var. Önceki 549 kareyle toplam 741 kareye ulaşıldı. Eğitim, doğrulama ve test ayrımı 518, 95 ve 128 kare.
- **Doğrulama / Sonuç** — [EMİN DEĞİLİM / DOĞRULANMALI] `checkpoints/sign_stop_v2_512x288_best.pt` için `experiments/sign_stop_v2/test_metrics.json` değerleri AP50 1,0000, AP50–95 0,8202 ve F1 0,9901. 50 doğru tespit, 1 yanlış tespit ve 0 kaçırma var. `test_raw_predictions.json` ile veri listesi eşleştirildiğinde 78 negatif karedeki tek yanlış alarmın 33 yeni zor negatifin dışında kaldığı görülüyor.
- **Raporda Vurgulanacak Nokta** — [EMİN DEĞİLİM / DOĞRULANMALI] Yeni alt kümede yanlış alarm görülmemesi, farklı test kümelerinde sınanan v1 ve v2 arasında kesin üstünlük göstermiyor.

## 28. DUR ve yaya geçidi komutları

- **Tarih / Aşama** — [SOHBETTEN KESİN] Kullanıcının 17 Aralık için bildirdiği yerel ve henüz commitlenmemiş kontrol değişiklikleri.
- **Karşılaşılan Sorun / Tetikleyici** — [SOHBETTEN KESİN] Yaya geçidi için başından beri hedef, aracın geçidin hemen önünde tamamen durmasıydı. Durma komutunun zamanlaması belirlenirken kameranın görüş açısı ve aracın geçidi ilk algıladığı konum dikkate alındı.
- **Alınan Karar ve Yapılan Değişiklik** — [SOHBETTEN KESİN] İlk algılamadan durma komutuna kadar DUR için 1 saniye, yaya geçidi için 2 saniye gecikme seçildi. Amaç, motorların durma tepkisi de hesaba katıldığında aracın levhanın veya geçidin hemen önünde durmasıydı. [EMİN DEĞİLİM / DOĞRULANMALI] `ml/signs/stop_action.py` gecikmeyi ve ek skor filtresini yönetiyor. `ml/signs/crosswalk_action.py` aynı mantığı devralıyor. `runtime/jetson/web_rc/lane_autonomous_web.py` DUR v2 için ek 0,70 alt sınırını, yaya v2 için model filtresini kullanıyor.
- **Doğrulama / Sonuç** — [EMİN DEĞİLİM / DOĞRULANMALI] Bir yeni uygun kare geri sayımı başlatıyor. İşaret kaybolsa da sayaç sürüyor. Varsayılan akışta `X` ile duruluyor, `START` bekleniyor ve yeniden başlatmada 4 saniye koruma uygulanıyor. Bu incelemede `test_stop_action.py` 10/10 ve `test_crosswalk_action.py` 7/7 geçti.
- **Raporda Vurgulanacak Nokta** — [SOHBETTEN KESİN] Bu süreler ilk algılamayla durma komutu arasındaki gecikmeyi ifade eder ve aracın durduktan sonra ne kadar bekleyeceğini belirlemez.

## 29. Web denetimleri ve paylaşılan son ayarlar

- **Tarih / Aşama** — [SOHBETTEN KESİN] 17 Aralık değişiklikleri ve kullanıcının son ayar olarak paylaştığı ekran. Ekranın çekim tarihi belirtilmedi.
- **Karşılaşılan Sorun / Tetikleyici** — [EMİN DEĞİLİM / DOĞRULANMALI] Her kontrol değerinin hangi sürüş gözlemine dayanarak seçildiği kayıtlarla eşleştirilemedi.
- **Alınan Karar ve Yapılan Değişiklik** — [EMİN DEĞİLİM / DOĞRULANMALI] `runtime/jetson/web_rc/web_control.py` ve `live_page.html` gecikme, skor ve onay karesi ayarlarını sunuyor. `134a43b` ile karşılaştırıldığında web varsayılanlarında EMA 0,55’ten 0,4’e, düz toleransı 0,06’dan 0,09’a, dış teker alt sınırı 145’ten 106’ya geçti.
- **Doğrulama / Sonuç** — [SOHBETTEN KESİN] Kullanıcı, aracın son ayarlarla sorunsuz çalıştığını ve daha kararlı sürdüğünü bildirdi. Ekranda `checkpoints/lane_kitkatv3_224x128_best.pt` seçili. `base_pwm=62`, `turn_boost=85`, `turn_pwm_cap=210`, `kp=8,5`, `kd=1,2`, `ema_alpha=0,4`, `deadband=0,09`, `corner_slowdown=0`, `min_corner_scale=0,6`, `min_outer_pwm=106`, `min_inner_pwm=-80`. [EMİN DEĞİLİM / DOĞRULANMALI] İnceleme sırasında yerel web testleri bellekte oluşturulan örnek model dosyaları ve yerel HTTP bağlantısıyla 7/7 geçti. İki davranış testi grubuyla toplam 24/24.
- **Raporda Vurgulanacak Nokta** — [EMİN DEĞİLİM / DOĞRULANMALI] Bildirilen kararlılık artışı nitel bir saha gözlemidir, tur sayıları ve koşullar kaydedilmeden sayısal başarı oranı çıkarılamaz.

## Git kayıtları | Kronolojik dizin

[EMİN DEĞİLİM / DOĞRULANMALI] Yerel Git geçmişindeki yazar saatleri UTC+03. Son kayıt, rapor kapsamındaki bileşenlerle özetlendi. Kodun cihaza dağıtıldığı gün ayrıca teyit edilmelidir.

| Kaynak durumu | Tarih ve saat | GitHub | Kayıt başlığı |
|---|---|---|---|
| [EMİN DEĞİLİM / DOĞRULANMALI] | 2026-10-14 01:31 | [bfc2e9f](https://github.com/apeacefulduck/ML-2026/commit/bfc2e9f7340af615596e6dea238c38b8a951af2d) | Initial commit |
| [EMİN DEĞİLİM / DOĞRULANMALI] | 2026-10-14 01:35 | [85a2817](https://github.com/apeacefulduck/ML-2026/commit/85a28173a222824babf383b8c0a5cb07fa623b03) | Create .gitkeep |
| [EMİN DEĞİLİM / DOĞRULANMALI] | 2026-10-14 01:36 | [bf7a2ab](https://github.com/apeacefulduck/ML-2026/commit/bf7a2ab0b65b07896a566d50bdfc59f59dad4cbb) | Add files via upload |
| [EMİN DEĞİLİM / DOĞRULANMALI] | 2026-10-14 01:39 | [54a12b7](https://github.com/apeacefulduck/ML-2026/commit/54a12b7b549b17c362f3fcb98eb618fb9f2a1b7f) | Update README with system block diagram |
| [EMİN DEĞİLİM / DOĞRULANMALI] | 2026-10-14 01:41 | [a4daf8f](https://github.com/apeacefulduck/ML-2026/commit/a4daf8f36856b390b948c07cf73022f8dd37c6b7) | Rename ML bloclk diagram.png to system_block_diagram.png |
| [EMİN DEĞİLİM / DOĞRULANMALI] | 2026-10-14 01:42 | [f0fdd6d](https://github.com/apeacefulduck/ML-2026/commit/f0fdd6d20c09912e968899a0068564228f06bc7d) | Update system block diagram image in README |
| [EMİN DEĞİLİM / DOĞRULANMALI] | 2026-11-29 03:08 | [d60fc96](https://github.com/apeacefulduck/ML-2026/commit/d60fc9623f179bbd2480f336f342eb7fb52efd8d) | Initial pilot lane-tracking pipeline, labels, splits, and baseline results |
| [EMİN DEĞİLİM / DOĞRULANMALI] | 2026-11-29 03:13 | [9a3e8ed](https://github.com/apeacefulduck/ML-2026/commit/9a3e8ed66ebea70478cf8ebc1917adcb73d36077) | Merge branch 'main' of https://github.com/apeacefulduck/ML-2026 |
| [EMİN DEĞİLİM / DOĞRULANMALI] | 2026-11-29 03:17 | [f752031](https://github.com/apeacefulduck/ML-2026/commit/f75203137f6f376b1517d383f4668cb6e8dd845e) | Add professional README with system block diagram and pilot results |
| [EMİN DEĞİLİM / DOĞRULANMALI] | 2026-11-29 03:41 | [1d72dc7](https://github.com/apeacefulduck/ML-2026/commit/1d72dc7c5b47dd022edd28e091411402e25f286c) | Add RAM caching and Experiment 2 (224x128) results (-40% x MAE) |
| [EMİN DEĞİLİM / DOĞRULANMALI] | 2026-11-29 22:18 | [50a0ba7](https://github.com/apeacefulduck/ML-2026/commit/50a0ba798d3d2a4ef4b7782f8f24cd41f56bfa0a) | Add Experiment 3 (initial + revised) results, labeler fixes, and full comparison |
| [EMİN DEĞİLİM / DOĞRULANMALI] | 2026-11-29 22:32 | [ff24733](https://github.com/apeacefulduck/ML-2026/commit/ff2473336fb46454373cca6754a06e7dc22de47c) | Add Jetson live LaneCNN inference preview script (motor-free) |
| [EMİN DEĞİLİM / DOĞRULANMALI] | 2026-11-29 22:57 | [df60cdf](https://github.com/apeacefulduck/ML-2026/commit/df60cdf9f6b0e1901d89b260f81325f3705d50d3) | Fix WindowsPath unpickling on Linux and add CUDA sm_87 fallback |
| [EMİN DEĞİLİM / DOĞRULANMALI] | 2026-11-29 23:07 | [28e39bf](https://github.com/apeacefulduck/ML-2026/commit/28e39bf174a2192caedb318a801b5b1c74f15b43) | Add telemetry CSV and sampled frame logging to Jetson live preview |
| [EMİN DEĞİLİM / DOĞRULANMALI] | 2026-11-30 17:03 | [3ce66f2](https://github.com/apeacefulduck/ML-2026/commit/3ce66f2f479d9ed2ead0c68ac550496d45088582) | Add Jetson autonomous lane-following serial controller (PWM + WASD) |
| [EMİN DEĞİLİM / DOĞRULANMALI] | 2026-11-30 17:13 | [bb23e65](https://github.com/apeacefulduck/ML-2026/commit/bb23e65e4fd2a011f4e727904d6249226a2187db) | Add files via upload |
| [EMİN DEĞİLİM / DOĞRULANMALI] | 2026-11-30 17:17 | [c91c644](https://github.com/apeacefulduck/ML-2026/commit/c91c6441874d2b8c0063e42024c89e90e2c42237) | Add test.jetson.ino matching calisankod.ino Pololu VL53L0X and motor polarity |
| [EMİN DEĞİLİM / DOĞRULANMALI] | 2026-11-30 17:49 | [82be3aa](https://github.com/apeacefulduck/ML-2026/commit/82be3aaced429863c3f787ffd83fd31c5b3e610b) | Increase skid-steer turning gain and add outer wheel boost for curves |
| [EMİN DEĞİLİM / DOĞRULANMALI] | 2026-11-30 18:07 | [c71ac17](https://github.com/apeacefulduck/ML-2026/commit/c71ac1729308678e7182582fe7fee8706290bd95) | Fix VL53L0X far-range (>2000mm) stop bug and add manual_drive_and_collect.py |
| [EMİN DEĞİLİM / DOĞRULANMALI] | 2026-11-30 18:28 | [2679a50](https://github.com/apeacefulduck/ML-2026/commit/2679a50d45179af71c403b298f54ea0882ac9aa9) | Allow manual_drive_and_collect.py to fall back to record-only mode when ESP32 is disconnected |
| [EMİN DEĞİLİM / DOĞRULANMALI] | 2026-11-30 19:22 | [4fc3a4a](https://github.com/apeacefulduck/ML-2026/commit/4fc3a4aa94fbf6bb9a94b436dca9170c122f0799) | Add Experiment 4 (933 ok samples with viraj1 + viraj1gece) and update default ckpt |
| [EMİN DEĞİLİM / DOĞRULANMALI] | 2026-11-30 19:49 | [a72b8d8](https://github.com/apeacefulduck/ML-2026/commit/a72b8d83d620cc04b4a01a1ef66a94e6903b6c0d) | Add EMA smoothing, PD damping, and gentle 85-PWM startup pulse |
| [EMİN DEĞİLİM / DOĞRULANMALI] | 2026-11-30 20:09 | [aeadf00](https://github.com/apeacefulduck/ML-2026/commit/aeadf00a629619fe01a4814bdf82653d811cab7a) | docs: add Jetson Orin Nano real-time telemetry analysis (13 sessions) |
| [EMİN DEĞİLİM / DOĞRULANMALI] | 2026-11-30 20:29 | [6004be2](https://github.com/apeacefulduck/ML-2026/commit/6004be20969f14ead7aaef3f69411c6353cddbe6) | feat(lane): add geometric/shadow/cutout augmentations (exp5, all metrics improved) |
| [EMİN DEĞİLİM / DOĞRULANMALI] | 2026-11-30 21:50 | [5c13ae0](https://github.com/apeacefulduck/ML-2026/commit/5c13ae029ac4144f8709ba9aaea3be709407682c) | feat(lane): label virajici2 (212 ok / 143 skip) and train exp6 (1148 ok) |
| [EMİN DEĞİLİM / DOĞRULANMALI] | 2026-11-30 22:01 | [def9cdc](https://github.com/apeacefulduck/ML-2026/commit/def9cdc982594ca0049997886bc2044329654494) | revert(lane): remove auto-labeled virajici2 and exp6 for manual labeling |
| [EMİN DEĞİLİM / DOĞRULANMALI] | 2026-11-30 22:15 | [c4493f7](https://github.com/apeacefulduck/ML-2026/commit/c4493f7c46c6eb7b5cd21a9522f4f2c7f5428c95) | feat(capture): hold-to-move WASD with PWM ramp, max cap, and live PWM HUD |
| [EMİN DEĞİLİM / DOĞRULANMALI] | 2026-11-30 23:31 | [c673781](https://github.com/apeacefulduck/ML-2026/commit/c6737813c110f602da493e10d3d59665a79ac57b) | feat(lane): train exp6 on 1197 manual labels (virajici2 + virajgercek) |
| [EMİN DEĞİLİM / DOĞRULANMALI] | 2026-12-01 00:44 | [8efe0b1](https://github.com/apeacefulduck/ML-2026/commit/8efe0b177cb8a7858fffa1e06e6b98d582346f92) | Add PWM calibration tool for ESP32-S3 |
| [EMİN DEĞİLİM / DOĞRULANMALI] | 2026-12-01 03:40 | [f752b4d](https://github.com/apeacefulduck/ML-2026/commit/f752b4da7128ff40306eabe56b92c02cb9468976) | tune(pwm): set base/normal PWM 70, startup 75, turn-boost 70 (max 140) |
| [EMİN DEĞİLİM / DOĞRULANMALI] | 2026-12-01 06:46 | [300de8f](https://github.com/apeacefulduck/ML-2026/commit/300de8f0dd8fd70a6f826337965fd05899743513) | Add 3-output v2 model, Start/Stop UI, and threaded video recorder |
| [EMİN DEĞİLİM / DOĞRULANMALI] | 2026-12-01 21:56 | [67161e8](https://github.com/apeacefulduck/ML-2026/commit/67161e8904e7a3fe0393d3f5f312252bc2ddd14a) | Prepare track_v2 pipeline, control safety tracker, and GUI camera collector |
| [EMİN DEĞİLİM / DOĞRULANMALI] | 2026-12-01 23:43 | [9a3d1d9](https://github.com/apeacefulduck/ML-2026/commit/9a3d1d9eed5902c386dcddde58b064771486ec7d) | Add track_v2 Exp 1 training, test evaluation, and updated reports |
| [EMİN DEĞİLİM / DOĞRULANMALI] | 2026-12-02 01:36 | [c036a0f](https://github.com/apeacefulduck/ML-2026/commit/c036a0f00192b4db409771be700e9c65db69f94c) | Run two-stage track_v2 training and compare Stage 1 vs Stage 2 on unseen test |
| [EMİN DEĞİLİM / DOĞRULANMALI] | 2026-12-02 03:07 | [0f433d4](https://github.com/apeacefulduck/ML-2026/commit/0f433d4badab5b528adbba09527d6b5684686ef5) | Train and evaluate relabeled track_v2 model (Exp 11) and fix labeler OneDrive lock |
| [EMİN DEĞİLİM / DOĞRULANMALI] | 2026-12-03 03:28 | [eede695](https://github.com/apeacefulduck/ML-2026/commit/eede6959c19a824ba7f4153f6892bb12c75a9347) | Train and compare reviewed track_v2 model (Exp 12 vs Exp 11) |
| [EMİN DEĞİLİM / DOĞRULANMALI] | 2026-12-03 03:59 | [97b78a6](https://github.com/apeacefulduck/ML-2026/commit/97b78a69c8914be28d72da60b50ec32e32f186d7) | Remove 35cm slowdown in ESP32 firmware and set stop threshold to 20cm |
| [EMİN DEĞİLİM / DOĞRULANMALI] | 2026-12-04 00:10 | [31e3cd6](https://github.com/apeacefulduck/ML-2026/commit/31e3cd618c4809d91a9e0f1e85b1be1140ac4924) | Train kitkat LaneCNN (224x128) and update PWM defaults (75/140) |
| [EMİN DEĞİLİM / DOĞRULANMALI] | 2026-12-05 18:24 | [eaac8a6](https://github.com/apeacefulduck/ML-2026/commit/eaac8a67a60fb0bdcd85de933fed781ab98e3b9f) | Train kitkat v2 LaneCNN (224x128) on kitkatv2 dataset |
| [EMİN DEĞİLİM / DOĞRULANMALI] | 2026-12-11 20:18 | [134a43b](https://github.com/apeacefulduck/ML-2026/commit/134a43bf1edd4b5fa2c89a9ac875ca571e1f667a) | DUR ve yaya geçidi modelleri, Jetson web kontrolü, TensorRT ve deney kayıtları |

## Rapor Öncesi Teyit Edilmesi Gereken Boşluklar

- [EMİN DEĞİLİM / DOĞRULANMALI] KitKat v3 saha karşılaştırmasının koşulları, eğitim tarihleri ve ilk akademik plandan sapma olup olmadığı.
- [EMİN DEĞİLİM / DOĞRULANMALI] Özgün Antigravity görüşmeleri, TensorRT ile fiziksel pist kaydı, aynı koşullarda FP16 ve FP32 doğruluk ve hız karşılaştırması, güncel Jetson servis seçenekleri.
- [EMİN DEĞİLİM / DOĞRULANMALI] STOP veri listesine girmeyen 11 negatif doğrulama karesinin eleme gerekçesi.
- [EMİN DEĞİLİM / DOĞRULANMALI] DUR v2 ve yaya geçidi v2 modellerinin ortak test koşullarındaki sonuçları.
- [EMİN DEĞİLİM / DOĞRULANMALI] Jetson’a yüklenen sürüm, üç modelin birlikte hızı, fiziksel durma mesafeleri ve son ayarlarla sürüş koşulları ve tamamlanan tur sayısı.

- [EMİN DEĞİLİM / DOĞRULANMALI] Erken dönem donanım değişikliklerinin kesin günleri, kullanılan pist ölçüleri ve otomatik etiketlerin geri alınma gerekçesi.
