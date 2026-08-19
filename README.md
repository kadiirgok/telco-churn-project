# Telco Churn Prediction — Müşteri Kaybı Tahmini

**Bitirme Projesi · Veri Bilimi**

## Özet

Bir telekom şirketi için müşteri kaybını (churn) tahmin eden bir sınıflandırma
modeli kuruldu. Projenin odağı yalnızca bir model eğitmek değil; ilk
denemede ortaya çıkan bir **veri sızıntısı (data leakage)** sorununu tespit
edip düzeltmek ve dengesiz veri setinde **recall**'ı iyileştirmekti.

## Karşılaşılan sorun: Veri sızıntısı

İlk modelde ön işleme adımları (özellikle aykırı değer temizleme) train/test
ayrımından **önce** tüm veri setine uygulanmıştı. Bu, test setinden gelen
bilginin dolaylı olarak eğitime sızmasına (data leakage) yol açıyordu ve
modelin gerçekte olduğundan daha iyi görünmesine sebep oluyordu.

**Çözüm:** Train/test ayrımı pipeline'ın en başına alındı; tüm ön işleme
adımları yalnızca eğitim verisi üzerinde `fit` edilip hem eğitim hem test
verisine `transform` olarak uygulandı.

## Özel bileşen: IQRClipper

Aykırı değerleri (outlier) temizlemek için scikit-learn'ün
`BaseEstimator` ve `TransformerMixin` sınıflarından türetilen özel bir
**`IQRClipper`** transformer'ı yazıldı. Bu sayede aykırı değer temizleme
işlemi klasik bir fonksiyon olarak değil, her modelin **Pipeline**'ına
gömülü bir adım olarak çalıştı — böylece IQR sınırları yalnızca eğitim
verisinden hesaplanıp test verisine sızıntı olmadan uygulanabildi.

## Dengesiz veri ile mücadele: Recall iyileştirme

Churn veri setleri genelde dengesizdir (kalan müşteri sayısı, ayrılan
müşteri sayısından çok daha fazladır). Bu, modelin "kimse ayrılmayacak"
diyerek yüksek accuracy ama düşük recall (gerçekten ayrılacak müşterileri
kaçırma) almasına yol açabilir.

**Uygulanan çözümler:**
- Model eğitiminde `class_weight='balanced'` parametresi kullanılarak
  azınlık sınıfına (churn=evet) daha fazla ağırlık verildi.
- `predict_proba()` çıktısı üzerinde bir **eşik (threshold) taraması**
  yapıldı — varsayılan 0.5 eşiği yerine, farklı eşik değerlerinde
  precision/recall dengesinin nasıl değiştiği ölçüldü ve iş hedefine
  (kaybedilecek müşteriyi mümkün olduğunca kaçırmama) en uygun eşik
  seçildi.

## Sonuç

Veri sızıntısı düzeltildikten sonra Recall skoru %50'den %80-86
seviyesine yükseldi. Model test setinde 49 müşteriyi gözden kaçırdı;
en büyük yanılgısı uzun süredir müşteri olan kişileri otomatik olarak
"sadık, ayrılmaz" olarak nitelendirmesiydi.

## Öğrenilen ders

Veri sızıntısı, modelin doğruluğunu gerçek dünyada yanıltıcı şekilde
yüksek gösterebilen, fark edilmesi zor ama kritik bir hata kaynağıdır.
Ön işleme adımlarının pipeline içine gömülmesi (fit/transform ayrımına
saygı göstererek), bu tür sızıntıları yapısal olarak engellemenin en
güvenilir yoludur. Ayrıca dengesiz sınıflandırma problemlerinde tek
başına accuracy yanıltıcıdır; recall ve eşik ayarı iş hedefine göre
ayrıca değerlendirilmelidir.

## Kullanılan teknolojiler

Python, pandas, scikit-learn (Pipeline, BaseEstimator, TransformerMixin,
class_weight, predict_proba), NumPy.
