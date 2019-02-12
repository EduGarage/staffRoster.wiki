## 1. Problemin Tanımlanması
 
**Nöbet planlayıcısı**nın; **kurum**u ve **personel**leri kaydedebileceği, kurum personelinin **nöbet tut(ulacak)acağı yerleri** belirleyebileceği, **nöbet dilimleri**ni belirleyebileceği, personelin **uygun zaman dilimleri**ni kaydedebileceği, personelin uygun zaman dilimleri ve nöbet yerlerine göre dağıtım yapabileceği, personelleri davet edebileceği, davet edilen personelin; kaydolabileceği ve giriş yapabileceği, **nöbet bilgileri**ni ve **nöbet istatistikleri**ni görebileceği, sistemin personeli nöbet bilgilerine göre uyarabileceği, **staff-roster uygulaması**nı tasarlamak.

## 2. Sınıf/Nesne Tanımlanması
* **Nöbet Planlayıcısı:** nesne, üzerinde tanımlı fiil var [Kurumun nöbet görevini dağıtan yetkili personelidir. __Örn: Okul Müdür Yardımcısı__]
* **Kurum:** nesne, üzerinde tanımlı fiil var [Nöbet görevlerinin çatısı altında gerçekleştiği yapıdır. __Örn: ABC Ortaokulu__]
* **Personel:** nesne, üzerinde tanımlı fiil var [Kurumda görevli çalışanlardır. __Örn: D. F. Öğretmen__]
* **Nöbet tutulacak yerler:** nesne, üzerinde tanımlı fiil var [Kurumda personelin nöbet tuttuğu birimlerdir. __Örn: Ön Bahçe__]
* **Nöbet dilimleri:** nesne, üzerinde tanımlı fiil var [Kurum personelinin nöbet tuttuğu zaman periyotlarıdır. __Örn: Sabah, Öğleden Sonra, Günlük__]
* **Uygun zaman dilimleri:** nesne değil, fiil personel üzerinden tanımlanmış [Personel sınıfının niteliği]
* **Nöbet istatistikleri:** nesne, üzerinde tanımlı fiil var [Personelin nöbet bilgilerini içeren bilgilerdir. __Örn: ABC Ortaokulu'nda D. F. Öğretmen Ön Bahçede 01/01/2019 Günü Günlük nöbet tutmuştur.__]

## 3. State'lerin Tanımlanması
* Sisteme Kaydolma (Personel)
* Sisteme Giriş yapma (Personel)
* Kurum Oluşturma (Nöbet Planlayıcısı)
* Nöbet yerlerini sisteme girme (Nöbet Planlayıcısı)
* Nöbet dilimleri sisteme girme (Nöbet Planlayıcısı)
* Personel bilgilerini girme (Nöbet Planlayıcısı)
* Personellerin uygun olduğu zaman dilimlerini girme (Nöbet Planlayıcısı)
* Nöbetlerin başlangıç ve bitiş tarihlerini belirleme (Nöbet Planlayıcısı)
* Nöbet dağılımı yapma
* Nöbet bilgilerini görüntüleme
* Kurum nöbet dağılımı görüntüleme
* Nöbet istatistiklerini görüntüleme