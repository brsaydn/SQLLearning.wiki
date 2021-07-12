


* Sayfa sayısı en fazla olan kitaba ait bilgileri listeyen iç içe select sorugusu.

`SELECT * FROM Kitap WHERE Sayfasayisi IN (SELECT MAX(Sayfasayisi) FROM Kitap)`

* Sayfa sayısı ortalama sayfa sayısından küçük olan kitapları listeleyen sorgu.

`SELECT * FROM Kitap WHERE Sayfasayisi < (SELECT AVG(Sayfasayisi) FROM Kitap)`

* Türü macera olan kitapları listeleyen iç içe select sorgusu.

`SELECT * FROM Kitap WHERE Kitap.KitapNo = (SELECT (Kitap.Kitapno) FROM Tur WHERE Turadi='Macera')`

* Kitap adı A harfi ile başlayan Yazarlara ait kitapları listesi.

`SELECT * FROM Kitap WHERE Kitap.YazarNo IN (SELECT Yazar.Yazarno FROM Yazar WHERE YazarAd LIKE 'a%')`

* İç içe select ile okunmayan kitapları listeleyen sorgu.

`SELECT * FROM Kitap WHERE Kitap.KitapNo NOT IN (SELECT DISTINCT Islem.KitapNo FROM Islem)`

* Ocak ayında okunmayan kitapların listesi

`SELECT * FROM Kitap WHERE Kitap.KitapNo NOT IN (SELECT DISTINCT Islem.KitapNo FROM Islem WHERE MONTH(Islem.Atarih)=1)`