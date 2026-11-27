# Motorlu Taşıt Parça Fırsat Haritası

**Kamuya açık verilerle motorlu taşıt parça ticaretinde fırsat pazarlarını arayan Power BI portföy projesi.** Avrupa'daki ağır vasıta (kamyon ve çekici) filosunun büyüklüğü ve yaşı, dünya motorlu taşıt parça ithalatı ve Türkiye'nin parça ihracatıyla yan yana okunur. Tek bir iş sorusuna cevap verir:

> Avrupa'da ağır vasıta filosu nerede büyük ve yaşlı; motorlu taşıt parça ticareti nerede güçlü ve Türkiye bu pazarlarda nerede duruyor?

Hiçbir şirkete özel veri, ad veya logo kullanılmaz; çalışma sektör pazar analizidir.

> **Kapsam uyarısı.** Bu rapor ağır ticari araç yedek parçası satışını doğrudan ölçmez. Talep sinyali ağır vasıta filosundan (yalnızca Avrupa) gelir; ticaret rakamları ise tüm motorlu taşıtların parçasından (HS 87.08, binek dahil) gelir. Ayrıntı aşağıda ve `docs/veri-kaynaklari.md` içinde.

![Harita](docs/ekran/01-harita.png)

## Hangi veri neyi ölçer?

| Veri | Kapsam | Araç sınıfı |
|---|---|---|
| Araç sayısı ve yaşı (Eurostat, ACEA) | Yalnızca Avrupa | **Ağır vasıta**: kamyon (>3,5 t) + çekici |
| Türkiye ihracatı (TÜİK, HS 87.08) | Ülke bazında | **Tüm motorlu taşıtlar**, binek dahil |
| Dünya ithalatı (Comtrade, HS 8708) | 170 ülke | **Tüm motorlu taşıtlar**, OEM (araç üretim) akışları dahil |
| Dünya ithalatı (Comtrade, HS 8704) | 170 ülke | Yük taşıtları, hafif pikaplar dahil |

HS kodları araç sınıfına göre ayrım yapmaz; 87.08 içinde ağır vasıta payı bilinmiyor.

## Skorlar

İki ayrı katman vardır ve skorlar birbirine karıştırılmaz:

- **Avrupa fırsat skoru (40 ülke):** araç sayısı (log), 10+ yaş payı ve araç sayısı büyümesinin yüzdelik sıra karışımı. Varsayılan ağırlıklar 40 / 40 / 20, raporda dilimleyicilerle değişir. Bu bileşenlerin üçü de ağır vasıta filosuna dayanır.
- **Dünya çekicilik skoru (170 ülke):** HS 8708 parça ithalatı büyüklüğü (log), 2023 tabanlı büyüme ve HS 8704 ithalatı (log) yüzdelik sıra karışımı, sabit 40 / 30 / 30. Üç bileşenin de olduğu pazarlar skorlanır. OEM olasılığı yüksek pazarlarda (HS 8708 payı toplam ithalatın %4'ünden fazla) büyüklük ve büyüme ağırlığı yarıya iner. Bu skor tüm motorlu taşıt parça ticaretini yansıtır.
- **Türkiye'nin konumu:** her Avrupa pazarı için ağır vasıta araç sayısı ve OEM üretim ülkesi göstergesine dayalı beklenen ihracat tahmin edilir ve TÜİK'in gerçek HS 87.08 ihracatıyla karşılaştırılır. Hedef ile gösterge aynı kapsamda olmadığı için kaba bir vekildir. "Hedef köşesi", skoru yüksek ama Türkiye'nin beklenenin altında kaldığı pazarlardır.

### Skorlar neyi ifade eder?

Üç skor da **sezgisel ön eleme göstergesidir**; standart veya doğrulanmış bir model değildir. Yüzdelik sıra, log dönüşümü ve ağırlıklı ortalama yaygın yapı taşlarıdır, ancak ağırlıklar (40/40/20, 40/30/30), eşikler (OEM için %4, küçük pazar için 5 mn $) ve OEM üretim sınırı (50 bin) bu çalışmada belirlenmiş varsayımlardır. Skorlar yalnızca pazarları birbirine göre sıralar; satış veya talep tahmini vermez. Ağırlıklar ve eşikler değişirse sıralama da değişebilir (aşağıdaki "Dayanıklılık kontrolü" bölümüne bakın). "Beklenen ihracat" 2024 verisiyle, 37 ülkede kurulan log-log regresyondan gelir (R² ≈ 0,84) ve kaba bir vekildir. Regresyon, ekranda gösterilen araç sayısıyla aynı kaynağı kullanır (8 ACEA ülkesinde ACEA, diğerlerinde Eurostat).

### Dayanıklılık kontrolü

Avrupa fırsat skorunun ağırlıkları (varsayılan 40 / 40 / 20) 10'ar puanlık adımlarla 33 farklı kombinasyonda denendi (her bileşen en az 10, en çok 70 puan).

- İlk 10 sıranın 10 ülkesinden dördü (Romanya, Finlandiya, Makedonya ve Moldova) kombinasyonların en az %85'inde ilk 10'da kaldı; İtalya %82'sinde, İspanya %76'sında.
- Kombinasyonların ortancasında ilk 10 listesi varsayılanla 7 ülke ortak; en kötü durumda 4 ülke. Sıra korelasyonu (Spearman) ortancada 0,83, en düşükte 0,60.
- Ağırlıklar varsayılandan en çok 10 puan saptığında (7 kombinasyon) en az 7 ülke ortak kalır, korelasyon en az 0,93 olur.

Yani liste ağırlıklara duyarlıdır: ağırlıklar çok oynarsa sıralama belirgin biçimde değişir. Sonuç "bu ülkeler kesin ilk 10" olarak değil, "bu ülkeler öncelikle incelenecek pazarlar" olarak okunmalıdır.

**Araç sayısı kaynağı:** İtalya, Yunanistan, Çekya, İrlanda, Slovakya, Belçika, İzlanda ve Slovenya için ACEA sayısı kullanılır. Bu sayı Eurostat'tan farklı olabilir (örneğin İtalya'da ACEA 988 bin, Eurostat 747 bin; Slovakya'da 78 bin, 40 bin). "Beklenen ihracat" regresyonu önceki sürümde bu 8 ülkenin bir kısmında Eurostat sayısını kullanıyordu; ekrandaki sayıyla uyuşmuyordu. Düzeltildi: regresyon artık ekrandaki sayıyla aynı kaynaktan kurulur. Sonuç: İtalya'nın ihracat boşluğu 238 mn $'dan 410 mn $'a çıktı ve Polonya'yı (387 mn $) geçti; Slovakya beklenenin altına geçti (boşluk +5 mn $); ilk üç boşluk (İtalya, Polonya, İspanya) toplam pozitif boşluğun yaklaşık %84'ünü taşır. Hangi kaynağın seçildiği İtalya ve Slovakya gibi ülkelerde sıralamayı değiştirir; bu yüzden bu iki ülke için sonuç temkinle okunmalıdır.

## Sayfalar

| # | Sayfa | İçerik |
|---|---|---|
| 1 | Harita | Dönen 3B küre, dört katman, ülke kartı, en çekici pazarlar listesi |
| 2 | Ülke profili | Seçilen ülke ve tedarikçileri, Türkiye ihracat çizgisi |
| 3 | Araç sayısı ve yaşı | Büyüklük, yaş yapısı ve zaman sekmeleri; yükselenler ve düşenler |
| 4 | Fırsat skoru | Büyüklük × eskime dörtlüsü, ilk 25 sıralama, nasıl okunur rehberi |
| 5 | Türkiye'nin konumu | Skor × ihracat düzeyi dörtlüsü, hedef köşesindeki pazarlar |
| 6 | Sektör analizi | Dünya parça ithalatı, en büyük 15 pazar, bölgeler, büyüme × Türkiye payı |
| 7 | Yöntem ve sınırlar | Hangi veri neyi ölçer, kaynaklar, skor yöntemleri, veri yılları, sınırlar |

| | |
|---|---|
| ![Harita: Türkiye ipucu](docs/ekran/02-harita-turkiye-ipucu.png) | ![Ülke profili: Türkiye](docs/ekran/03-ulke-profili-china.png) |
| ![Ülke profili](docs/ekran/04-ulke-profili.png) | ![Araç sayısı ve yaşı](docs/ekran/05-arac-sayisi-yasi.png) |
| ![Fırsat skoru](docs/ekran/06-firsat-skoru.png) | ![Türkiye'nin konumu](docs/ekran/07-turkiyenin-konumu.png) |
| ![Sektör analizi](docs/ekran/08-sektor-analizi.png) | ![Yöntem ve sınırlar](docs/ekran/09-yontem-ve-sinirlar.png) |

## Çalıştırma

Gerekenler: Power BI Desktop (Windows) ve internet bağlantısı.

1. **Önizleme özelliklerini aç:** Dosya → Seçenekler → Önizleme özellikleri → *Power BI Project (.pbip) kayıt seçeneği*, *Anlamsal modeli TMDL biçiminde depola*, *Raporları gelişmiş meta veri (PBIR) biçiminde depola*. Power BI Desktop'ı yeniden başlat.
2. `MotorluTasit_Parca_Ticareti_Firsat_Haritasi.pbip` dosyasını aç. Veri modelin içine gömülüdür; klasör yolu ayarlamak gerekmez.
3. Üstte "Refresh now" uyarısı çıkarsa yenile. Açılışta bir kez "cyclic reference" hatası görünebilir; kapatıp yeniden yenilemek yeter.
4. Sayfalar arasında alttaki sayfa sekmelerini kullan. Raporun içindeki menü düğmeleri düzenleme modunda Ctrl + tık ister.

### HTML Content görseli

Harita, listeler, KPI şeritleri ve Yöntem sayfası AppSource'daki **HTML Content** özel görseliyle çizilir. Görsel DAX ölçüsünden HTML üretir; yazı tipleri ve kütüphaneler internetten yüklendiği için çevrimdışı çalışmaz. Bu görseller çapraz filtreleme yapmaz ve Power BI Service'te kuruluş politikası tarafından engellenebilir.

## Depo yapısı

```
MotorluTasit_Parca_Ticareti_Firsat_Haritasi.pbip           proje dosyası
MotorluTasit_Parca_Ticareti_Firsat_Haritasi.Report/        rapor (PBIR)
MotorluTasit_Parca_Ticareti_Firsat_Haritasi.SemanticModel/ model (TMDL): tablolar, ölçüler, M sorguları
veri/                                                       işlenmiş CSV'ler (6 dosya; modele gömülü verinin kaynağı, inceleme için)
docs/veri-kaynaklari.md                                     kaynaklar, doğrulamalar, sınırlar
docs/ekran/                                                 ekran görüntüleri
```

## Sınırlar

- HS 87.08, binek otomobiller dahil tüm motorlu kara taşıtlarının genel aksam ve parçasıdır. Türkiye ihracatı (2025: 7,44 mlr $) ve dünya ithalatı bu kodun tamamıdır, OEM akışları da içindedir; ağır vasıta payı bilinmiyor.
- Araç sayısı ve yaşı verisi yalnızca Avrupa için var; yaş ihracatta görünmez.
- Skor tahmin değil, önceliklendirme aracıdır. Yatırım veya ticaret kararından önce şirketin kendi satış ve pazar verisiyle doğrulanmalıdır.
- Rusya ve Belarus 2023 sonrası ithalat bildirmediği için dünya katmanında yoktur; Türkiye'nin 2025 ülke bazlı ihracatının yaklaşık %4,6'sı (338 mn $) bu iki ülkeye gider.
- "Türkiye payı" ithalatçı ülkelerin bildirimine dayanır; TÜİK ihracatı bu bildirimin medyanda 1,29 katıdır (çeyrekler arası 0,97–2,14), yani pay alt sınır olarak okunmalıdır.
- Eurostat ve ACEA araç sayıları bazı ülkelerde belirgin farklıdır (örneğin İtalya'da ACEA 988 bin, Eurostat 747 bin). 8 ACEA ülkesinde tüm hesaplar ACEA sayısıyla yapılır; İtalya ve Slovakya'nın ihracat boşluğu kaynağa duyarlıdır.

## Veri atıfı ve kullanım koşulları

`veri/` klasöründeki dosyalar ham veri değil, bu çalışma için işlenmiş ve birleştirilmiş türev tablolardır (ülke kodu eşleme, yıl seçimi, pay, büyüme ve skor hesapları eklenmiştir). Kaynaklar:

| Kaynak | Kullanım | Not |
|---|---|---|
| Eurostat (`road_eqs_lorroa`, `demo_pjan`) | Araç sayısı, yaş, nüfus | Eurostat içeriği CC BY 4.0 ile lisanslıdır; kaynak gösterilir. |
| ACEA, *Vehicles on European Roads* (Ocak 2026) | Yaş sınıfı Eurostat'ta olmayan 8 ülke için (İtalya, Yunanistan, Çekya, İrlanda, Slovakya, Belçika, İzlanda, Slovenya) araç sayısı, 10+ yaş payı ve büyüme | Raporun telif notu, içeriğin ACEA'nın yazılı izni olmadan çoğaltılmasına izin vermediğini ve izin verilen hâllerde ACEA'nın kaynak gösterilmesini şart koştuğunu belirtir. Burada yalnızca bu 8 ülkenin birkaç göstergesi, analiz girdisi olarak yer alır. ACEA talep ederse bu değerler kaldırılır. |
| TÜİK Dış Ticaret İstatistikleri | Türkiye ihracatı, HS4 × ülke, 2022-2025 | Kaynak gösterilerek istatistiksel analiz için kullanılmıştır. Ayrı bir yeniden kullanım lisansı belirtilmemiştir; TÜİK talep ederse ilgili dosya kaldırılır. |
| UN Comtrade (herkese açık önizleme API) | HS 87, 8704, 8708 ithalatı; ilk 5 tedarikçi | Comtrade, hesaplanmış göstergeleri ("transformed data") yayımlandığı hâlinden ayırır. Burada ülke başına birkaç değer ve türetilmiş pay, büyüme ve skor sütunları vardır; toplam kayıt sayısı Comtrade'in orijinal veri için belirlediği 100.000 kayıt eşiğinin çok altındadır. |

Bu özet hukuki görüş değildir. Verileri başka bir yerde yeniden kullanacaksanız her kaynağın güncel kullanım koşullarını kendiniz kontrol edin.

## Lisans

Depodaki özgün çalışma (rapor tanımı, DAX ölçüleri, M sorguları, belgeler) [MIT lisansı](LICENSE) ile paylaşılır. `veri/` klasöründeki ve modele gömülü veriler bu lisansın dışındadır; yukarıdaki kaynakların kendi koşulları geçerlidir.

## Yazar

Emre Çakır · [github.com/emre-cakir0](https://github.com/emre-cakir0)
