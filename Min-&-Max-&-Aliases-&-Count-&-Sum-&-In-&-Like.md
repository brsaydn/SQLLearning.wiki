`Select Max(UnitPrice) From Products` --UnitPrice field ında **max** değere sahip kaydı gösterir.

`Select Min(UnitPrice) From Products` --UnitPrice field ında **min** değere sahip kaydı gösterir.

`Select Min(UnitPrice) as MinimumPrice From Products` --UnitPrice en düşük değere sahip kaydı getir ve (**as** komutu) MinimumPrice ismi ile göster.

`Select Count(*) From Customers` -- **COUNT** komutu Customers tablosundaki toplam kayıt sayısını gösterir.

`Select Count(*) From Customers Where Country = 'Germany'` --Customers tablosundaki ülkesi almanya olan toplam kayıt sayısını gösterir.

`Select SUM(UnitsInStock) as TotalStock from Products` -- **SUM** komutu ile tablodu saysısal değer taşıyan ilgili fieldaki sayıları toplayarak gösterebilirz. 

// In Operator

Select * From Customers Where Country in ('Germany','Francy')







