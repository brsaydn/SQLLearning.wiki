**// max**

`Select Max(UnitPrice) From Products` --UnitPrice field ında **max** değere sahip kaydı gösterir.

**// min**

`Select Min(UnitPrice) From Products` --UnitPrice field ında **min** değere sahip kaydı gösterir.

`Select Min(UnitPrice) as MinimumPrice From Products` --UnitPrice en düşük değere sahip kaydı getir ve (**as** komutu) MinimumPrice ismi ile göster.

**// Count**

`Select Count(*) From Customers` -- **COUNT** komutu Customers tablosundaki toplam kayıt sayısını gösterir.

`Select Count(*) From Customers Where Country = 'Germany'` --Customers tablosundaki ülkesi almanya olan toplam kayıt sayısını gösterir.

**// Sum**

`Select SUM(UnitsInStock) as TotalStock from Products` -- **SUM** komutu ile tablodu saysısal değer taşıyan ilgili fieldaki sayıları toplayarak gösterebilirz. 

**// In**

`Select * From Customers Where Country in ('Germany','Francy')` -- **In** komutu ile Customers tablosunda ülkesi Almanya ve Fransa olanları getirir

**// Like**

`Select * From Products Where ProductName Like 'C%'` --**Like** operatörü ile ProductName'i C ile başlayan kayıtları getirmemizi sağlar. **%** sembolünü sona koyarsak baş harfi C olanlar başa koyarsak son harfi C ile biten kayıtları getirir. Aynı şekilde **'Chi%'** gibi kullanımlar ile Chi ile başlayan kayıtları veya biten kayıtları listeyebiliriz. 

`Select * From Products Where ProductName Like '&Es%'` --**Like** operatörünün tırnak içinde başa ve sona **%** işareti yetleştirilmesi ile ProductName alanında içerisinde Es geçen kayıtları listeyebiliriz.

`Select * From Products Where ProductName Like 'C%e'` --'C' ile başlayıp 'e' ile biten kayıtları getirir.

`Select * From Products Where ProductName Like '_a%'`  --**Like** operatöründe tırnak içinde **'_'**  karakteri kullanımı ile ikinci harfi a olan kayıtları getirir. **'__a%'** bu şekilde üçüncü karakteri a olan kayıtlar şeklinde geliştirilebilir.
