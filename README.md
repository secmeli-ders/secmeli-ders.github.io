<p align="center">
  <a href="https://secmeli-ders.github.io/"><img src=".github/gorsel/giris.png" alt="Seçmeli'nin giriş ekranı: dönemini seç, dersleri gör" width="100%"></a>
</p>

# Seçmeli

İstanbul Bilgi Üniversitesi Endüstri Mühendisliği öğrencileri için seçmeli ders rehberi.
Dönemini seç, dersleri karşılaştır, programını kur.

### [Siteyi aç: secmeli-ders.github.io](https://secmeli-ders.github.io/)

> [!NOTE]
> Deneme sürümüdür ve okulun resmî sitesi değildir. Kayıttan önce dersin açık olduğunu ve saatini okulun sisteminden kontrol et.

## Neden var?

Bölüm planında 12 seçmeli ders yeri var, bazı listelerde ise 200'den fazla ders duruyor. Hangisinin sana uyduğunu görmek için dersleri tek tek açıp okuman gerekiyor. Seçmeli, 428 dersi tek yerde toplar ve yan yana koyar.

## Neler yapabilirsin?

- **Dönemine göre bak.** Sınıfını ve dönemini seç, yalnız o dönem alabileceğin listeler gelsin.
- **Notun nereden geldiğini gör.** Her dersin sınav, proje, ödev ve sunum payı renkli bir şeritte durur. İstersen yalnız sınavsız dersleri bırak.
- **Ara ve süz.** Konu, gün, saat, dil, hoca ya da ön koşula göre daralt. "Stok", "hukuk", "müzik" gibi Türkçe sözcüklerle de arayabilirsin.
- **Karşılaştır.** Kararsız kaldığın dersleri yan yana aç.
- **Haftanı kur.** Zorunlu ve alttan derslerini de ekle, dolu saatlerini işaretle. Dersler çakışırsa uyarır. ÇAP ya da yandal yapıyorsan ikinci bölümünü de ekleyebilirsin.
- **Yedek seç.** Asıl derste yer kalmazsa hangisine geçeceğini önceden belirle.
- **İşe göre bak.** Üretim planlama, tedarik zinciri, kalite, süreç iyileştirme, proje yönetimi ve danışmanlıkla ilgili dersleri gör.

| Karşılaştırma | Haftalık program |
|---|---|
| ![İki dersin not dağılımıyla yan yana karşılaştırması](.github/gorsel/karsilastirma.png) | ![Derslerin haftalık çizelgesi](.github/gorsel/program.png) |

## Bilgiler nereden geliyor?

- Ders bilgileri okulun herkese açık 2026-27 ders kataloğundan alındı. Son güncelleme: 28 Aralık 2026.
- Kısa özetler okulun metni değildir, yapay zekâ yardımıyla yazıldı. Okulun kendi metni ders sayfasında ayrıca durur.
- İş alanlarındaki görevler ABD Çalışma Bakanlığı'nın meslek sayfalarından özetlendi.
- Katalogda olmayan bilgi tahmin edilmez, "yazmıyor" diye gösterilir.

## Seçtiklerin sende kalır

Hesap açman gerekmez. Listen ve programın yalnız kendi tarayıcında saklanır. Sitede izleme aracı, reklam ya da çerez yoktur.

## Nasıl çalışıyor?

Sunucusu olmayan, düz HTML, CSS ve JavaScript ile yazılmış bir site. Dışarıdan hiçbir kitaplık ya da yazı tipi yüklemez. Bu depo sitenin yayındaki hâlini tutar.

| Klasör | İçinde ne var? |
|---|---|
| `js/` | Ekranlar ve etkileşim |
| `cekirdek/` | Arama, süzme ve veri okuma |
| `veri/` | Ders bilgileri (JSON) |
| `metin/` | Arayüz metinleri |
| `css/`, `yazitipi/` | Görünüm ve Libre Franklin yazı tipi |

Kendi bilgisayarında açmak için:

```bash
git clone https://github.com/secmeli-ders/secmeli-ders.github.io.git
cd secmeli-ders.github.io
python -m http.server 8000
```

Sonra tarayıcıda `http://localhost:8000` adresini aç.

## Yanlış bir bilgi mi gördün?

Ders sayfasının altındaki **Yanlış bilgi bildir** düğmesini kullan ya da [buradan yaz](https://github.com/secmeli-ders/secmeli-ders.github.io/issues). Yazdığını herkes görür, kişisel bilgi ekleme.

## Kim yaptı?

Merhaba, ben [Kaan](https://github.com/Tumerkaan). Endüstri Mühendisliği 4. sınıf öğrencisiyim. Mezun olmadan önce, bu dersleri rahatça karşılaştırıp seçebileceğiniz bir yer bırakmak istedim. Kodu, tasarımı ve ders özetlerini yapay zekâ yardımıyla hazırladım.

## In English

Seçmeli is an unofficial elective course guide for Industrial Engineering students at Istanbul Bilgi University. It puts 428 elective courses in one place so students can filter them by topic, schedule and grading, compare them side by side, and build a weekly plan with conflict warnings. It is a static site with no accounts and no tracking. The course data comes from the university's public catalogue. This is a trial version that opens in Turkish; the EN button on the right switches it to English.
