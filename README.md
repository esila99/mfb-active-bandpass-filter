# 4. Derece MFB Aktif Bant Geçiren Filtre

**Durum:** Geliştirme Aşamasında (WIP) — LTspice simülasyonu ve breadboard prototip ölçümleri tamamlandı; PCB tasarımı henüz yapılmadı.

8 kHz – 40 kHz geçirme bandına ve yaklaşık 11 (~20,8 dB) kazanca sahip, Multiple Feedback (MFB) topolojisinde tasarlanan 4. derece Butterworth aktif bant geçiren filtre çalışması. Bu depo; devre şematiğini, LTspice simülasyon dosyalarını, hesap/veri tablosunu, breadboard ve osiloskop ölçüm görüntülerini bir arada içerir.

![Devre Şematiği](schema.png)

## Hedeflenen Özellikler

| Parametre | Değer / Seçim |
| :--- | :--- |
| **Topoloji** | 4. derece Multiple Feedback (MFB) |
| **Filtre Yaklaşımı** | Butterworth |
| **Geçirme Bandı** | 8 kHz – 40 kHz |
| **Hedef Kazanç** | 11 (~20,8 dB) |
| **Aktif Elemanlar** | TL071CN, NE5532P |
| **Pasif Elemanlar** | E96 serisi metal film dirençler, polyester film kondansatörler |
| **Simülasyon Ortamı** | LTspice |
| **Mevcut Doğrulama** | Breadboard prototip ve osiloskop ölçümleri |

## Proje Durumu ve Yol Haritası

- [x] MFB topolojisi hesaplamaları ve bileşen değerlerinin belirlenmesi
- [x] LTspice simülasyon kurulumu ve Bode / kazanç grafiklerinin çıkarılması
- [x] Breadboard kurulumu ve osiloskop ölçümleri
- [ ] Ölçüm ve simülasyon farklarının tablo üzerinden son kontrolü
- [ ] KiCad veya Altium Designer üzerinde şematik ve PCB yerleşimi
- [ ] Kart üretimi sonrası son donanım doğrulaması

## Tasarım Tercihleri

- **MFB topolojisi:** İki adet 2. derece katın kaskat bağlanmasıyla kompakt bir yapıda 4. derece Butterworth karakteristiği hedeflendi.
- **Pasif eleman seçimi:** Kesim frekansı kaymalarını sınırlamak için **E96 serisi metal film dirençler** ve seramik yerine daha kararlı **polyester film kondansatörler** tercih edildi.
- **Op-amp seçimi:** Çalışma frekans bandı ve düşük gürültü gereksinimleri nedeniyle TL071CN ve NE5532P ile denemeler yapıldı.

## Simülasyon Çıktıları

### Bode Grafiği
![Bode Grafiği](bode_plot.png)

### Kazanç Grafiği
![Kazanç Grafiği](gain_plot.png)

## Breadboard ve Osiloskop Ölçümleri

Fiziksel testlerde kesim frekansları ve kazanç değerlerinde simülasyona göre sapmalar gözlemlendi. Bu farkların başlıca nedenleri gerçek bileşen toleransları ve breadboard hatlarındaki parazitik kapasitans/endüktans etkileridir.

### Breadboard Prototipi
![Breadboard Prototipi](breadboard.jpeg)

### Osiloskop Görüntüleri
![Osiloskop Ölçümü 1](scope_1.jpeg)
![Osiloskop Ölçümü 2](scope_2.jpeg)
![Osiloskop Ölçümü 3](scope_3.jpeg)
![Osiloskop Ölçümü 4](scope_4.jpeg)

## Karşılaşılan Sorunlar ve Notlar

- İlk denemelerde arızalanan bir TL071 entegresi alternatif bir op-amp ile değiştirildi; ardından görülen düşük kazanç üzerine tüm bağlantılar kontrol edilip devre breadboard üzerinde yeniden kuruldu.
- 40 kHz civarındaki aktif filtrelerde breadboard parazitikleri ölçüm doğruluğunu sınırladığı için bir sonraki adımda PCB prototipine geçilmesi planlanıyor.

## Ekip ve Kişisel Katkım

Bu çalışma bir grup çalışması olarak geliştirildi. Projedeki temel katkılarım:

- MFB filtre hesaplamaları ve bileşen değerlerinin belirlenmesi
- LTspice simülasyon kurulumu ve grafik çıktıları
- Breadboard kurulumu, ölçüm ve hata ayıklama

## Depo Dosyaları

- [`mfb_filter.asc`](mfb_filter.asc) — LTspice devre ve simülasyon dosyası
- [`mfb-active-bandpass-filter.xlsx`](mfb-active-bandpass-filter.xlsx) — Hesaplama ve ölçüm veri tablosu
- [`mfb-active-bandpass-filter-rapor.pdf`](mfb-active-bandpass-filter-rapor.pdf) — Proje raporu
- `schema.png` — Devre şematiği
- `bode_plot.png`, `gain_plot.png` — Simülasyon Bode ve kazanç grafikleri
- `breadboard.jpeg` — Fiziksel breadboard kurulumu
- `scope_1.jpeg` – `scope_4.jpeg` — Osiloskop ölçüm görüntüleri
