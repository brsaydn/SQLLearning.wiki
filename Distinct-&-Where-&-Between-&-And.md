`Select distinct QuantityPerLimit From Products` -- **distinct **komutu istenen field a ait mükerrer kayıtları birleştererek gösterir.

`Select Count(*) From Products` -- **Count **parametresi Tablodaki toplam kayıt sayısını gösterir

`Select Count(distinct QuantityPerLimit) From Products` -- Tablodaki QuantityPerLimit fieldın daki kayıtları mükerrerleri birleştirerek toplam kayıt sayısını tek satırda gösterir.

**// Where**

`Select * From Products Where CategoryID = 1` -- Kategori ID 1 olan productları getir.

`Select * From Products Where UnitPrice >= 10.00 and UnitPrice <= 25.00` -- Fiyatı 10 dan büyük ve 25 den küçük olan kayıtları listeler.

`Select * From Products Where UnitPrice >= 10.00 and UnitPrice <= 25.00 Order By unitPrice` -- ve küçükten büyüğe listele.

**Between**

`Select * From Products Where UnitPrice between 10.00 and 25.00 Order By unitPrice` -- **between** parametresi iki değer arasındaki değerleri listelemek için kullanılır.
