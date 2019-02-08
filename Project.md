## 1. Problemin Tanımlanması
 
* **Nöbet planlayıcısı** **kurum** _oluşturur_. 
* **Nöbet planlayıcısı** **nöbet** _yerlerini sisteme girer_.
* **Nöbet planlayıcısı** _nöbet dilimlerini girer_.
* **Nöbet planlayıcısı** **personel** _bilgilerini girer_.
* **Nöbet planlayıcısı** nöbet tutacak _personellerin uygun olduğu zaman dilimlerini girer_.
* **Nöbet planlayıcısı** nöbet dağılımı için _başlangıç ve bitiş tarihlerini belirler_.
* **Nöbet planlayıcısı** _nöbet dağılımı yapar_. (Dağıtım şeklini de belirler)

* **Personel** sisteme _kaydolur_. 
* **Personel** sisteme _giriş yapar_. 
* **Personel** _nöbet bilgilerini görüntüler_. 
* **Personel** _kurum nöbet dağılımını görüntüler_.
* **Personel** **nöbet istatistiklerini** _görüntüler_.

* Sistem nöbet bilgileri için Personeli uyarır.

## 2. Sınıf/Nesne Tanımlanması
* Personel: Nesne (Extend Nöbet Planlayıcısı)
* Kurum: Nesne
* Nöbet: Nesne
* Nöbet istatistikleri: Nesne

## 3. State'lerin Tanımlanması
* Sisteme Kaydolma (Personel)
* Sisteme Giriş yapma (Personel)
* Kurum Oluşturma (Nöbet Planlayıcısı)
* Nöbet yerlerini sisteme girme (Nöbet Planlayıcısı)
* Nöbet bilgilerini sisteme girme (Nöbet Planlayıcısı)
* Personel bilgilerini girme (Nöbet Planlayıcısı)
* Personellerin uygun olduğu zaman dilimlerini girme (Nöbet Planlayıcısı)
* Nöbetlerin başlangıç ve bitiş tarihlerini belirleme (Nöbet Planlayıcısı)
* Nöbet dağılımı yapma
* Nöbet bilgilerini görüntüleme
* Kurum nöbet dağılımı görüntüleme
* Nöbet istatistiklerini görüntüleme