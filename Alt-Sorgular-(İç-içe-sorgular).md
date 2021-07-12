


// Sayfa sayısı en fazla olan kitaba ait bilgileri listeyen iç içe select sorugusu.

`SELECT * FROM Kitap WHERE Sayfasayisi IN (SELECT MAX(Sayfasayisi) FROM Kitap)`


Sayfa sayısı ortalama sayfa sayısından küçük olan kitapları listeleyen sorgu.
select * from kitap where sayfasayisi <(select avg(sayfasayisi) from kitap)

Türü macera olan kitapları listeleyen iç içe select sorgusu.
select * from kitap where kitap.kitapno=(select (kitap.kitapno) from tur where turadi='Macera')

Kitap adı A harfi ile başlayan Yazarlara ait kitapları listesi.
select * from kitap where kitap.yazarno in (select yazar.yazarno from yazar where yazarad like 'a%')

İç içe select ile okunmayan kitapları listeleyen sorgu.
select * from kitap where kitap.kitapno not in (select distinct islem.kitapno from islem)

Ocak ayında okunmayan kitapların listesi
select * from kitap where kitap.kitapno not in (select distinct islem.kitapno from islem where MONTH(islem.atarih)=1)