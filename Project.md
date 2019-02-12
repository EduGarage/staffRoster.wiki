## 1. Problemin Tanımlanması
 
**Nöbet planlayıcısı**nın; **kurum**u kaydedebileceği, **personel**leri kaydedebileceği, kurum personelinin **nöbet tut(ulacak)acağı yerleri** belirleyebileceği, **nöbet dilimleri**ni belirleyebileceği, personelin **uygun zaman dilimleri**ni kaydedebileceği, personelin uygun zaman dilimleri ve nöbet yerlerine göre dağıtım yapabileceği, personelleri davet edebileceği, personelin; sisteme kaydolabileceği, sisteme giriş giriş yapabileceği, **nöbet bilgileri**ni görüntüleyebileceği, **nöbet istatistikleri**ni görüntüleyebileceği, sistemin personeli nöbet bilgilerine göre uyarabileceği, **staff-roster uygulaması**nı tasarlamak.

## 2. Sınıf/Nesne Tanımlanması
* **Nöbet Planlayıcısı:** nesne, üzerinde tanımlı fiil var [Kurumun nöbet görevini dağıtan yetkili personelidir. _Örn: Okul Müdür Yardımcısı_]
* **Kurum:** nesne, üzerinde tanımlı fiil var [Nöbet görevlerinin çatısı altında gerçekleştiği yapıdır. _Örn: ABC Ortaokulu_]
* **Personel:** nesne, üzerinde tanımlı fiil var [Kurumda görevli çalışanlardır. _Örn: D. F. Öğretmen_]
* **Nöbet tutulacak yerler:** nesne, üzerinde tanımlı fiil var [Kurumda personelin nöbet tuttuğu birimlerdir. _Örn: Ön Bahçe__]
* **Nöbet dilimleri:** nesne, üzerinde tanımlı fiil var [Kurum personelinin nöbet tuttuğu zaman periyotlarıdır. _Örn: Sabah, Öğleden Sonra, Günlük__]
* **Uygun zaman dilimleri:** nesne değil, fiil personel üzerinden tanımlanmış [Personel sınıfının niteliği]
* **Nöbet istatistikleri:** nesne, üzerinde tanımlı fiil var [Personelin nöbet bilgilerini içeren bilgilerdir. _Örn: ABC Ortaokulu'nda D. F. Öğretmen Ön Bahçede 01/01/2019 Günü Günlük nöbet tutmuştur._]
* **staff-roster:** uygulamanın adı 

## 3. State'lerin Tanımlanması
Nöbet planlayıcısının; **kurumu kayde(tmek)debileceği**, **personelleri kayde(tmek)debileceği**, kurum personelinin **nöbet tut(ulacak)acağı yerleri belirle(mek)yebileceği**, **nöbet dilimlerini belirle(mek)yebileceği**, **personelin uygun zaman dilimlerini kayde(tmek)debileceği**, personelin **uygun zaman dilimleri ve nöbet yerlerine göre dağıtım yap(mak)abileceği**, **personelleri davet e(tmek)debileceği**, davet edilen personelin; **sisteme kaydol(mak)abileceği**,  **sisteme giriş yap(mak)abileceği**, **nöbet bilgilerini görüntüle(mek)yebileceği**, **nöbet istatistiklerini görüntüle(mek)yebileceği**, sistemin personeli **nöbet bilgilerine göre uyar(mak)abileceği**, **staff-roster uygulamasını tasarlamak**.

* Kurumu kaydetme (Nöbet Planlayıcısı)
* Personelleri kaydetme (Nöbet Planlayıcısı)
* Nöbet tutulacak yerleri belirleme (Nöbet Planlayıcısı)
* Nöbet dilimlerini belirleme (Nöbet Planlayıcısı)
* Personelin uygun zaman dilimlerini kaydetme (Nöbet Planlayıcısı)
* Uygun zaman dilimleri ve nöbet yerlerine göre dağıtımı yapma (Nöbet Planlayıcısı)
* Personelleri davet etme (Nöbet Planlayıcısı)
* Sisteme kaydolma (Personel)
* Sisteme giriş yapma (Personel)
* Nöbet bilgilerini görüntüleme (Personel)
* Nöbet istatistiklerini görüntüleme (Personel)
* Nöbet bilgilerine göre uyarma (Sistem)
* staff-Roster uygulamasını yazma