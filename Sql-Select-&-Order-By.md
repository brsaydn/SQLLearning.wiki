* **Select** * **From Products** -- Product tablosundaki kayıtları listeler

* **Select** ProductId, ProductName, UnitProduct **From** Products -- Products tablosundaki *(tüm kayıtlar) yerine görünmesini istediğimiz fieldları listeler.

* NOT: Bir execute içerisinde birden fazla komut satırı yazılmış ve sadece bir komutu çalıştırmak istiyorsak o komutu seçip komutu execute ederiz.
* -- yorum satırı haline getirir.

* **Select** ProductId, ProductName, UnitProduct * **From** Products -- Yanlamasına uzun tablolarda veya belirli fieldları başta görmek istediğimiz tablolarda * 'dan önce görmek istediğimiz fieldları yazarak hızlıca o kolonları başa getirebiliriz. İstediğimiz kolonlar başa gelerek devamında tüm tablo yeniden listelenir.

* **Select** * **From** Products **Order By** ProductName -- tabloyu ProductName fieldına göre A-Z ye sıralı şekle getirip listeler. 
* **Select** * **From** Products **Order By** ProductName `**desc**` -- desc komutu ile ProductName Z-A 'ya göre sıralı şekilde listelenir.

 