# Veri kaynakları ve kontroller

Rapor, motorlu taşıt parça ticaretinde fırsat pazarlarını arar: Avrupa'da ağır vasıta (kamyon ve çekici) filosu nerede büyük ve yaşlı, parça ticareti nerede güçlü ve Türkiye nerede duruyor? Ağır ticari araç yedek parçası satışını doğrudan ölçmez. Hiçbir şirkete özel veri, ad veya logo kullanılmaz.

## Hangi veri neyi ölçer?

| Veri | Kapsam | Araç sınıfı |
|---|---|---|
| Araç sayısı ve yaşı (Eurostat, ACEA) | Yalnızca Avrupa | **Ağır vasıta**: kamyon (>3,5 t) + çekici |
| Türkiye ihracatı (TÜİK, HS 87.08) | Ülke bazında | **Tüm motorlu taşıtlar**, binek otomobiller dahil |
| Dünya ithalatı (Comtrade, HS 8708) | 170 ülke | **Tüm motorlu taşıtlar**, OEM (araç üretim) akışları dahil |
| Dünya ithalatı (Comtrade, HS 8704) | 170 ülke | Yük taşıtları, hafif pikaplar dahil |

HS kodları araç sınıfına göre ayrım yapmaz; 87.08 içinde ağır vasıta payı bilinmiyor. Ağır vasıta sinyali yalnızca Avrupa araç sayısı ve yaşından, ayrıca dünya skorundaki HS 8704'ten gelir.

## Kaynaklar (`veri/` klasöründeki CSV'ler bunların işlenmiş hâlidir)

| Kaynak | Kullanım | Tablo |
|---|---|---|
| Eurostat `road_eqs_lorroa` | Kamyon + çekici stoku, yaş sınıfları, 2016-2025 | `filo` |
| ACEA, Vehicles on European Roads (Ocak 2026) | Eurostat'ta yaş sınıfı olmayan ülkeler için 10+ yaş payı, araç sayısı, 2020-24 büyüme | `filo`, `avrupa` |
| Eurostat nüfus (`demo_pjan`) ve GSYİH | 1000 kişi başına araç, ölçek göstergeleri | `filo`, `avrupa` |
| TÜİK Dış Ticaret (Tarife4 × ülke, 2022-2025) | Türkiye ihracatı, HS 87.08 ve diğer kodlar | `tr_ihracat` |
| UN Comtrade (herkese açık önizleme API) | HS 87, 8704, 8708 ithalatı 2020-2025; her ülkenin ilk 5 tedarikçisi | `dunya_pazar`, `tedarikci` |

Veriyi yeniden kullanırken her kaynağın kendi atıf ve kullanım koşullarına uyun. Eurostat içeriği CC BY 4.0 ile lisanslıdır. ACEA *Vehicles on European Roads* (Ocak 2026) raporunun telif notu, içeriğin yazılı izin olmadan çoğaltılmasına izin vermez; bu çalışmada yalnızca 8 ülkenin (İtalya, Yunanistan, Çekya, İrlanda, Slovakya, Belçika, İzlanda, Slovenya) birkaç göstergesi analiz girdisi olarak kullanıldı. TÜİK için ayrı bir yeniden kullanım lisansı belirtilmemiştir. Comtrade hesaplanmış göstergeleri orijinal veriden ayırır; `veri/` içindeki Comtrade değerleri küçük hacimlidir ve türetilmiş sütunlar içerir. Bu not hukuki görüş değildir.

## Tablolar

| CSV | Satır | Anahtar | İçerik |
|---|---|---|---|
| `ulke.csv` | 215 | `iso3` | Ülke boyutu: Türkçe/İngilizce ad, kıta, dünya bölgesi, Avrupa katmanı bayrağı |
| `avrupa.csv` | 40 | `iso3` | Avrupa analiz tablosu (2024 araç sayısı, yaş, büyüme, Türkiye ihracatı, beklenen ihracat, fırsat skoru) |
| `filo.csv` | 360 | `iso3` × `yil` | Avrupa araç sayısı ve yaş yapısı, zaman serisi |
| `dunya_pazar.csv` | 170 | `iso3` | Dünya parça ithalatı, 2023 tabanlı büyüme, çekicilik skoru bileşenleri |
| `tedarikci.csv` | 850 | `iso3` × `sira` | Her ülkenin ilk 5 tedarikçisi (2025 veya son yıl) |
| `tr_ihracat.csv` | 3.670 | `yil` × `hs4` × `iso3` | TÜİK ihracatı, ülke bazında |

## Doğrulamalar

- Eurostat kamyon + çekici toplamı, TÜİK "Kamyon" araç sayısıyla Türkiye için birebir tuttu (2023: 959.793, 2024: 1.000.326, 2025: 1.033.919).
- TÜİK dış ticaret: yıl × HS4 alt toplamları ülke satırlarının toplamıyla birebir (fark 0). HS 87.08 ihracatı: 2022 5,88 / 2023 6,49 / 2024 6,93 / 2025 7,44 milyar USD.
- Comtrade: 2025'te 129 raportörün HS 87, 8704 ve 8708 değerleri toplu çağrıdan alındı. İlk 5 tedarikçi toplamı, 129 ülkenin tamamında dünya değeriyle birebir tuttu.
- Eurostat ile ACEA'yı örtüşen 22 ülkede karşılaştırma: 10+ yaş payı korelasyonu 0,92, ortalama fark +1,2 puan (medyan +3,7 puan; Malta −28, Birleşik Krallık +17 puan uç değerlerdir). Bir ülke için iki kaynak aynı hesapta karıştırılmaz: 8 ACEA ülkesinde araç sayısı, yaş ve "beklenen ihracat" regresyonu aynı (ACEA) sayıyı kullanır. Eurostat ile ACEA sayıları bazı ülkelerde belirgin farklıdır (İtalya +%32, Slovakya +%96, İrlanda +%17; Yunanistan −%13, Belçika −%7, Çekya −%2).
- Türetilmiş sütunların tamamı (CAGR'ler, yüzdelik sıralar, çekicilik ve fırsat skorları, beklenen ihracat, boşluklar, pay ve oranlar) ham sütunlardan yeniden hesaplandı; farklar 1e-6'nın altında. Tablolar arası anahtarlar (iso3) eşleşir; Türkiye ihracatı `tr_ihracat` ile `avrupa` ve `dunya_pazar` arasında birebir tutar (dünya tablosunda ithalatçının son yılıyla eşleşir).
- Denetimde düzeltilenler: (1) 8 ACEA ülkesinde "beklenen ihracat" regresyonu ve kişi başı araç sayısı artık ekrandaki ACEA sayısıyla hesaplanır; (2) dünya çekicilik skoru yalnızca üç bileşenin de olduğu pazarlarda tutulur (CSV'de iki bileşenle skorlanmış 15 pazar boşaltıldı, Power BI ile aynı); (3) İrlanda ve Makedonya'da Eurostat'ın bildirmediği 20+ yaş bandı sıfır değil boş; (4) İrlanda ve Slovenya'da ACEA başlık payıyla Eurostat yaş bantları karışmaz.

## Bilinen sınırlar

- **HS 87.08 ağır vasıtaya özgü değildir.** Kod, binek otomobiller dahil tüm motorlu kara taşıtlarının genel aksam ve parçasını kapsar. Türkiye ihracatı (2025: 7,44 mlr $) ve dünya ithalatı bu kodun tamamıdır; OEM (araç üretim) akışları da içindedir. Bu yüzden OEM üretim ülkeleri aynı araç sayısında kabaca 6–8 kat daha fazla parça ticareti gösterir (log-log regresyon katsayısından: Türkiye ihracatında 5,9 kat, 36 Avrupa ülkesinin ithalatında 8,0 kat) ve skorda ayrıca işaretlenip ağırlığı düşürülür.
- Araç yaşı ihracatta görünmez; yalnızca talep göstergesidir. Skor tahmin değil, önceliklendirme aracıdır; yatırım veya ticaret kararından önce şirketin kendi satış ve pazar verisiyle doğrulanmalıdır.
- İtalya ve Slovakya'da ACEA ile Eurostat araç sayısı birbirinden çok uzak olduğu için Türkiye'nin konumu analizinde bu iki ülkenin boşluğu kaynağa duyarlıdır.
- Avrupa dışında araç sayısı verisi yoktur; bu yüzden Avrupa ve dünya skorları karıştırılmaz.
- "Beklenen ihracat" ağır vasıta araç sayısıyla tüm HS 87.08 ihracatını tahmin eder; hedef ile gösterge aynı kapsamda olmadığı için kaba bir vekildir.
- Bulgaristan, Gürcistan ve Sırbistan için yaş verisi hiçbir kaynakta yok: Avrupa skoru boş. Moldova, Arnavutluk, Kosova, Karadağ ve Birleşik Krallık büyüme verisi güvenilmediği için iki bileşenle skorlanır.
- Rusya ve Belarus 2023-2025 için Comtrade'e bildirim yapmıyor (son yıl 2020); Ukrayna 2025'te yok. Haritada kapsam dışı olarak görünür.
- Comtrade ile TÜİK'in Türkiye rakamları birebir tutmaz (ayna oranı çoğu ülkede 1,0-1,25×).
- Kıbrıs (Rum Kesimi) için TÜİK kaydı yoktur.
- Büyüme nominal USD'dir; 2020 pandemi çukuru nedeniyle 2023 tabanı kullanılır.
