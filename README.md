<div align="center">

# MentorMind

**Etüt merkezleri ve dershaneler için öğrenci takip, sınav analizi ve yapay zekâ destekli çalışma koçu platformu**

Yönetici · Öğretmen · Veli · Öğrenci — hepsi tek bir yerde, telefonda da uygulama gibi.

<img src="images/giris-koyu-tema.png" alt="MentorMind giriş ekranı (koyu tema)" width="860">

</div>

> **Bu depo bir vitrin (showcase) deposudur: kaynak kod içermez.**
> Projenin ne yaptığını ekran görüntüleriyle anlatır. Tüm görüntüler **uydurma (sentetik) verilerle** hazırlanmıştır; gerçek öğrenci, veli ya da öğretmen bilgisi yoktur.
> MentorMind, Fırat Üniversitesi Yazılım Mühendisliği **bitirme projesi** olarak geliştirilmektedir.

---

## İçindekiler
1. [Neden MentorMind?](#neden-mentormind)
2. [Kimler kullanır?](#kimler-kullanır)
3. [Sınav ve analiz](#1-sınav-ve-analiz)
4. [Yapay zekâ çalışma koçu](#2-yapay-zekâ-çalışma-koçu)
5. [Motivasyon: rozet, seri, aylık sıralama](#3-motivasyon-rozet-seri-ve-aylık-sıralama)
6. [Ders programı sihirbazı](#4-ders-programı-sihirbazı)
7. [Birebir ders, duyuru ve bildirim](#5-birebir-ders-duyuru-ve-bildirim)
8. [Telefonda uygulama gibi](#6-telefonda-uygulama-gibi)
9. [Güvenlik ve KVKK](#7-güvenlik-ve-kvkk)
10. [Kalite](#kalite)
11. [Kullanılan teknolojiler](#kullanılan-teknolojiler)

---

## Neden MentorMind?

Etüt merkezleri deneme sınavı sonuçlarını çoğunlukla Excel tablosu ya da PDF karne olarak paylaşıyor. Veli "çocuğum matematikte 12 net yaptı" bilgisini görüyor, ama **hangi konuda takıldığını**, bu eksiğin sınavdan sınava **tekrar edip etmediğini** ve **ne yapılması gerektiğini** göremiyor. Öğretmen de sınıfın ortak zayıf konularını elle çıkarmak zorunda kalıyor.

MentorMind bu boşluğu kapatır:

- Sınav sonuçlarını ve yayıncı karnelerini **tek yüklemeyle** içeri alır,
- **konu bazında** analiz eder, tekrar eden eksikleri bulur,
- öğrenciye **kişisel bir haftalık çalışma planı** önerir ve planın işe yarayıp yaramadığını sonraki sınavlarda **ölçer**,
- her sınıfın kendi gün ve saatine göre **tüm kurumun ders programını tek tuşla** çıkarıp öğretmenlere atar,
- ders programını, birebir ders taleplerini, duyuruları ve bildirimleri aynı yerden yönetir.

## Kimler kullanır?

| Rol | Ne yapar? |
|---|---|
| **Yönetici** (kurum) | Öğrenci/sınıf/öğretmen yönetir, sınav ve karne yükler, ders programını hazırlar, duyuru yapar, aylık sıralamayı görür |
| **Öğretmen** | Kendi sınıflarının analizini görür, çalışma planlarını izler, müsait saatlerini ve birebir ders taleplerini yönetir |
| **Veli** | Çocuğunun sonuçlarını ve çalışma planını sade bir dille izler (salt okunur) |
| **Öğrenci** | Kendi analizini görür, planını kabul eder, görevlerini işaretler, rozet kazanır, birebir ders ister |

<div align="center">
<img src="images/yonetici-genel-bakis.png" alt="Yönetici genel bakış paneli" width="860">
<br><sub>Yönetici paneli: kurumun durumu tek bakışta (sentetik veri)</sub>
</div>

---

## 1. Sınav ve analiz

**Excel ile toplu yükleme.** Öğrenciler, cevap anahtarı ve öğrenci cevapları Excel'den yüklenir. Önizleme hatayı yüklemeden önce gösterir; hiçbir kayıt yanlışlıkla oluşmaz. Net, LGS kuralıyla (3 yanlış 1 doğruyu götürür) otomatik hesaplanır.

**Yayıncı karnesi (Sınavza).** Yayınlardan gelen birleştirilmiş karne dosyası tek tıkla içeri alınır: öğrenci numarasından bulunur, ders ve konular eşleştirilir, her karne **tarihçe** olarak saklanır. Yönetici yayınlamadan veli ve öğrenci karneyi göremez.

<div align="center">
<img src="images/karne-onizleme.png" alt="Karne yükleme önizlemesi" width="760">
<br><sub>Karne yükleme: kaydetmeden önce önizleme; ders toplamları ve çalışılması gereken konular</sub>
</div>

**Konu bazlı analiz.** Sadece "kaç net" değil: hangi konuda kaç soru soruldu, kaçı doğru, hangi eksik **sınavdan sınava tekrar ediyor**, net gelişimi nasıl. Veli ve öğrenci için sade bir dille anlatılır; teknik terim yok.

<div align="center">
<img src="images/veli-analiz.png" alt="Veli analiz ekranı" width="760">
<br><sub>Veli ekranı: sade özet, net gelişimi grafiği, ders ve konu başarısı</sub>
</div>

**Karneden analiz.** Karne yüklenen öğrencinin sayfasında net gelişimi, ders başarısı ve "Çalışılmalı" etiketli konular görünür.

<div align="center">
<img src="images/karne-veli.png" alt="Karne analizi (veli görünümü)" width="760">
</div>

**Sınıf analizi (öğretmen/yönetici).** Sınıfın ders ortalamaları, **en zayıf konuları**, öğrenci sıralaması ve çalışma planı ilerlemesi bir arada.

<div align="center">
<img src="images/sinif-analizi.png" alt="Sınıf analizi" width="620">
</div>

---

## 2. Yapay zekâ çalışma koçu

Analizden çıkan zayıf konulara göre öğrenci için **haftalık çalışma planı** hazırlanır. Plan; hangi gün hangi konudan kaç soru çözüleceğini söyler ve her cümlesi hangi veriye dayandığını gösterir.

<div align="center">
<img src="images/ai-plan-taslak.png" alt="Yapay zekâ çalışma planı taslağı" width="760">
<br><sub>Plan taslağı: kaynak etiketleriyle gerekçe, günlere dağıtılmış görevler, onay/ret</sub>
</div>

**Yapay zekâya güvenmek zorunda kalmadan kullanmak için tasarlandı:**

- **Anonim veri.** Dış yapay zekâ servisine öğrencinin adı, numarası, okulu, e-postası, telefonu, veli bilgisi ya da tek tek cevapları **gönderilmez**. Yalnızca "S1, D1, K1" gibi etiketli ders/konu adları ve doğru-yanlış-boş sayıları gider. Öğrenci "Yapay zekâya hangi veri gidiyor?" bağlantısından bunu kendisi görebilir.
- **Sayılar doğrulanır.** Modelin yazdığı her sayının, atıf yaptığı verideki bir sayı olması zorunludur. Uydurulmuş ya da yanlış sayı içeren plan reddedilir.
- **Yedek plan.** Model yanıt vermez ya da doğrulamadan geçemezse sistem kurallarla çalışan yedek koça geçer; öğrenci plansız kalmaz. *(Görüntülerdeki planlar gerçek modelle (Claude Haiku 5.5) üretilmiştir; plan kartındaki rozet hangi modelin yazdığını gösterir.)*
- **İnsan onayı.** Plan, öğrenci ya da öğretmen onaylamadan başlamaz.
- **Etki ölçümü.** Sonraki sınav ya da karne geldiğinde "planladığın konuda ilerleme oldu mu?" bilgisi hesaplanır ve plana işlenir.

<div align="center">
<img src="images/ai-hangi-veri-gidiyor.png" alt="Yapay zekâya hangi veri gidiyor?" width="760">
<br><sub>Şeffaflık: öğrenci ve veli, dış servise ne gittiğini ve ne gitmediğini kendisi görür</sub>
</div>

<div align="center">
<img src="images/ai-plan-ogrenci.png" alt="Öğrencinin plan ekranı" width="760">
<br><sub>Öğrenci: planı kabul eder, görevleri işaretler, çözdüğü soru sayısını ve zorluğu girer</sub>
</div>

---

## 3. Motivasyon: rozet, seri ve aylık sıralama

Öğrenci görevleri tamamladıkça **rozet** kazanır ve art arda çalıştığı günler **seri** olur. Bu veri deterministik hesaplanır, yani tamamen görev kayıtlarından çıkar.

<div align="center">
<img src="images/rozet-ve-seri.png" alt="Rozetler ve seri" width="760">
</div>

**Aylık sıralama ve ödül.** Yönetici ay sonunda görevleri yapan ve neti artan öğrencileri görür. Puan şeffaftır: tamamlanan görev, çözülen soru, görev yapılan gün ve net artışından oluşur. **Hiç görev yapmayan öğrenci sıralamaya girmez**; böylece çalışmadan gelen net artışı ödül almaz. İlk 3 öğrenciye (ve velilerine) ay sonunda tebrik e-postası gider; ödülü kurum belirler.

<div align="center">
<img src="images/aylik-siralama.png" alt="Aylık sıralama" width="760">
</div>

**Durum özeti.** Öğrenciyi bulduktan sonra tek düğmeyle son net, plan ilerlemesi, rozetler, karneye göre öncelikli konular ve uyarılar ("4 gündür görev yok") görünür. Veliye iletilmek üzere **hazır bir mesaj** da üretilir. Bu özet sayılara dayanır, yapay zekâ kullanmaz.

<div align="center">
<img src="images/durum-ozeti.png" alt="Öğrenci durum özeti" width="760">
</div>

---

## 4. Ders programı sihirbazı

> ### Tek tuşla tüm kurumun ders programı
> Her sınıfın **kendi eğitim günleri ve saatleri** vardır (örn. 8. sınıflar hafta içi 16:00–20:00, 5. sınıflar hafta sonu 10:00–16:00). Yönetici bu saatleri, her dersin haftalık ders sayısını ve öğretmenleri bir kez girer; **tek bir tuşla** tüm sınıfların ve tüm öğretmenlerin haftalık programı birlikte yerleştirilir. Öğretmenler derslerine otomatik atanır, kimse iki yerde olmaz. Yönetici taslağı inceler, beğenmezse başka bir seçenek üretir; beğenirse tek tuşla yayınlar ve herkese bildirim gider. Elle tek tek saat ve öğretmen girmek gerekmez.

Ders programını tek tek saat ve öğretmen girerek hazırlamak zahmetli. Sihirbaz bunu adım adım, seçerek yapar:

1. **Ders süresi** (kaç dakika ders, kaç dakika teneffüs),
2. **Öğretmenlerin müsait saatleri**: saat tablosunda tıklayarak,
3. **Sınıflar**: eğitim günleri ve saatleri, her dersten haftada kaç ders (örn. Sosyal 2, Matematik 5) ve dersin öğretmeni,
4. **Programı oluştur**: sistem çakışmasız bir taslak yerleştirir,
5. **İnceleme ve yayın**: sınıfa ya da öğretmene göre görüp "başka bir seçenek üret" diyebilir, beğenirse tek tuşla herkese yayınlarsınız.

<div align="center">
<img src="images/program-sihirbazi.png" alt="Ders programı sihirbazı" width="760">
<br><sub>Sihirbaz: taslak program, yerleşen ders sayısı ve uyarılar</sub>
</div>

**Yerleştirme neden yapay zekâ değil, algoritma?** Bir ders programında aynı öğretmenin iki yerde olmaması **garanti** edilmelidir. Bu yüzden yerleştirme belirlenimci bir algoritmayla yapılır: öğretmen ve sınıf çakışması **olmaz** (kesin kural); dersleri haftaya yaymaya ve sınıfın gününde boşluk bırakmamaya çalışır (tercih); aynı girdi aynı sonucu verir.

**Öğretmenler için birebir saatler.** Öğretmenlerin derslerinden artan müsait saatlerden, yöneticinin istediği kadar **birebir ders saati** ayrılır. Öğrenciler bu saatlerden ders talep eder.

**Değişiklik isteği.** Program yayınlandıktan sonra öğretmen, öğrenci ve veli program sayfasından değişiklik isteği yazar; yönetici istekleri görür, programı yeniden hazırlar ve "çözüldü" işaretler.

<div align="center">
<img src="images/program-degisiklik-istekleri.png" alt="Program değişikliği istekleri" width="760">
</div>

<div align="center">
<img src="images/ders-programi.png" alt="Haftalık ders programı" width="760">
<br><sub>Yayınlanan haftalık ders programı</sub>
</div>

---

## 5. Birebir ders, duyuru ve bildirim

**Birebir ders talebi (randevu mantığı).** Öğrenci önce dersi, sonra öğretmeni seçer; öğretmenin **boş saatleri** listelenir (öğretmenin dersleri, bekleyen talepler ve öğrencinin kendi programı düşülerek hesaplanır). Öğrenci kısa bir açıklama yazıp talep eder, öğretmen kabul ederse ders iki tarafın programına eklenir.

<div align="center">
<img src="images/birebir-ders-talebi.png" alt="Birebir ders talebi" width="760">
</div>

**Öğretmen müsaitliği.** Öğretmen birebir ders verebileceği günleri ve saatleri kendisi belirler.

<div align="center">
<img src="images/ogretmen-musaitlik.png" alt="Öğretmen müsaitlik kartı" width="760">
</div>

**Hedefli duyurular.** Duyuru tüm kuruma, bir sınıfa, bir öğrenciye ya da bir branşın öğretmenlerine gönderilebilir. Her rol yalnızca kendini ilgilendiren duyuruyu görür.

<div align="center">
<img src="images/duyuru.png" alt="Duyuru oluşturma" width="760">
</div>

**E-posta bildirimleri.** Sınav/karne yayını, plan onayı, görev hatırlatması, yeni program ve ay sonu tebriği için e-posta gider. Bildirimler önce bir **giden kutusuna** yazılır; e-posta servisi aksarsa kaybolmaz, artan bekleme süreleriyle yeniden denenir. Yönetici hangi e-postanın gittiğini ve hangisinin beklediğini görür. E-postalarda **not, skor ya da öğrenci adı bulunmaz**; yalnızca "yeni bir şey var, giriş yapın" bilgisi gider.

<div align="center">
<img src="images/bildirimler.png" alt="Bildirim kuyruğu" width="760">
</div>

---

## 6. Telefonda uygulama gibi

Veliler ve öğrenciler uygulamayı çoğunlukla telefondan açar. MentorMind mobil için ayrıca düzenlenmiştir: alt sekme çubuğu, taşmayan grafikler, okunaklı konu çubukları. **Ana ekrana eklenebilir (PWA)**; kişisel veri çevrimdışı önbelleğe alınmaz. **Açık, koyu ve sistem teması** desteklenir.

<table align="center">
<tr>
<td align="center"><img src="images/mobil-giris.png" alt="Mobil giriş" width="200"><br><sub>Giriş</sub></td>
<td align="center"><img src="images/mobil-veli-ana-sayfa.png" alt="Mobil veli ana sayfa" width="200"><br><sub>Veli ana sayfa</sub></td>
<td align="center"><img src="images/mobil-analiz.png" alt="Mobil analiz" width="200"><br><sub>Analiz</sub></td>
<td align="center"><img src="images/mobil-koyu-tema.png" alt="Mobil koyu tema" width="200"><br><sub>Koyu tema</sub></td>
</tr>
</table>

---

## 7. Güvenlik ve KVKK

Öğrenci verisi (özellikle küçüklerin) hassastır. Güvenlik bir sonradan eklenti değil, tasarımın parçasıdır:

- **Kurumlar arası izolasyon.** Her kurumun verisi veritabanı düzeyinde ayrıdır; bir kurum başka kurumun verisini göremez (testlerle doğrulanır).
- **Rol ve ilişki tabanlı yetki.** Veli yalnızca kendi çocuğunu, öğretmen yalnızca kendi sınıflarını görür. Yetkisiz kayıt "yok" gibi davranır, varlığı sızmaz.
- **Oturum güvenliği.** Kısa ömürlü erişim anahtarı, yenilenen ve çalınmaya karşı izlenen oturum çerezi (JavaScript okuyamaz), hatalı denemede hesap kilitleme, giriş ve şifre sıfırlama için hız sınırı.
- **Yönetici için iki aşamalı doğrulama.** Şifreden sonra e-postaya gelen 6 haneli kod (10 dakika geçerli, tek kullanımlık, 5 yanlış denemede kod geçersiz olur).
- **KVKK araçları.** Yönetici bir öğrencinin tüm verisini **JSON olarak indirebilir** ve talep halinde **kalıcı olarak silebilir** (onay için öğrencinin adı yazılır).
- **Şeffaf yapay zekâ.** Dış servise ne gittiği ve ne gitmediği kullanıcıya açıkça gösterilir.
- **Şifre politikası.** Güçlü şifre zorunluluğu; ilk girişte geçici şifre değiştirilir.

---

## Kalite

- **214 otomatik API testi** (gerçek PostgreSQL'e karşı): kurumlar arası izolasyon, yetki, oturum güvenliği, net hesabı, analiz, yapay zekâ doğrulayıcısı, bildirim kuyruğu, karne aktarımı, ders programı yerleştirme algoritması ve dokümantasyon güncelliği.
- **25 uçtan uca senaryo** (Playwright): gerçek tarayıcıda yönetici, öğretmen, veli ve öğrenci akışları, mobil görünüm ve tema. Bu sayfadaki ekran görüntüleri bu testlerin çıktısıdır.
- **Yük ve ani yoğunluk testleri:** 100 öğrencilik bir kurumun eş zamanlı kullanımı için yapıldı; bulunan sorunlar (bağlantı havuzu, hız sınırı) düzeltildi.
- **Sürekli entegrasyon:** her değişiklikte derleme, test ve Docker ile uçtan uca doğrulama.
- **Tek komutla kurulum:** Docker Compose ile veritabanı, API ve web arayüzü birlikte ayağa kalkar.

## Kullanılan teknolojiler

| Katman | Teknoloji |
|---|---|
| Sunucu | C# · .NET 10 · ASP.NET Core · Entity Framework Core |
| Veritabanı | PostgreSQL |
| Arayüz | React 19 · TypeScript · Vite · TanStack Query · özel tasarım sistemi |
| Yapay zekâ | Anthropic Claude (anonim veriyle) + kural tabanlı yedek koç |
| E-posta | Brevo (işlem e-postaları) |
| Test | xUnit · Playwright |
| Dağıtım | Docker Compose · GitHub Actions |

---

<div align="center">

**Durum:** geliştirme sürüyor · bitirme projesi, Fırat Üniversitesi Yazılım Mühendisliği

Geliştirici: [@merveozberk1](https://github.com/merveozberk1)

<sub>Bu depodaki görüntüler sentetik verilerle hazırlanmıştır. Kaynak kod bu depoda paylaşılmaz; tüm hakları saklıdır.</sub>

</div>
