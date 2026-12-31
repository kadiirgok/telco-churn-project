# Churn Projesi — Rapor

## 1. Özet
-Veri üzerinde data temizlme ve outlier kontrol gerçekleştirdim .
-Null değerler ve bozuk datalar temzilendi.
-Tablo çoğunlu str'di int çevirildi model eğitimi için .
-GridSearchCV kullanarak doğru model seçimi yaptım en çok Random Forset olduğu bulundu . 
-Model hata payı ve kaçırdığı yerler kontrol ettim . 

## 2. Veriyi tanıma ve temizlik
-Data üzerinde genel olarak çok bozuk bir yapı yoktu sadece kullanılmaz customerId gibi tabloları sildim genel anlamda data temizdi.
-Müşterilerin sadece az bir kısmı ayrıldığı için datada bir dengesizlik vardı bunun içinde class_weight='balanced' kullanıldı 


## 3. Kurduğun modeller ve karşılaştırma
-Genel anlamda GridSearchCV kullanarak  model seçimi yapıldı . 
- Genel analamda en başarılı olan Random Forset oldu veri sızıntısıda kapatınca.


## 4. Model ne kadar güvenilir?
-Müşetilerin bir çoğu şirkette kaldığı için Accuracy skor yüksek çıkması normal bir durumdu amacımız giden az saydıdaki müşterileri tespit etmek .
-Giden Müşterili tespit etmek için recall skorlarına baktım orda veri sızıntısı kapattık dan sonra yüzde 50 den yüzde 80 - 86 seviyesine çıkardım .
-Karar eşikleri ile beraber ne kadar iyi sonuc vereceği de kod içerisinde yazdım.


## 5. Model nerede yanılıyor?
-Model gözden kaçırdığı 49 kişi var . uzun süredir bizimle olan kişileri ayrılmaz sadık olarak nitelendirmekte en büyük yanılgısı bu .
-Ayrılacak  müşteriyi gözden kaçırmanın şirkete maliyeti, kalacak  müşteriye yanlışlıkla indirim yapmaktan çok daha fazladır.
-Bu yüzden modelin gidenleri yakalaması çok önemlidir.


## 6. Tavsiye
Müşterilerin en önemli ayrılma nedenleri toplam fatura  ,aylık fatura , ve müşteri olam süresi ,
Uzun süredir müşteri olanlar daha ve belli bir kotadan üstüne indirim uygulanması veya indirim teklifleri ile kalmasını sağlamak .


## 7. Daha fazla zamanım olsa
-Şirkete gelen şikayet kayıları gibi durumlarda daha detay analiz yapılmasını isterdim.
-Anket değerlendirme gibi arastırmalarla daha derine indirgemek isterim elimizdeki verlilerden fatura ödeme ve kalma süresi göstersede farklı etgenlerle olmakta bunların tespitini isterdim .