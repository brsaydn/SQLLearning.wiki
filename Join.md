**// Join**

`Select * From Products as p Join Categories as c on p.CategoryID = c.CategoryID` --**Join** fonksiyonu kullanımı öncelikle **as** parametresi ile tablolara birer alias veriyoruz örnekte Products tablosuna p Categories tablosuna c aliası verildi, devamında **on** parametresi ile verdiğimiz aliasları belirterek Products tablosunun CategoryID alanı ile Categories tablosunun CategoryID alanını eşitleyerek Join işlemini yapıyoruz. Bu şekilde iki tabloyu tüm alanlarıyla birleşik görüntüsünü elde ederiz.

`Select c.CategoryID, c.CategoryName, p.ProductID, p.ProductName, p.UnitPrice From as p`
`Join`
`Categories as c on CategoryID = c.CategoryID`

--Üstte tüm kolonları birleştirdiğimiz örnekte bu sefer sadece istediğimiz field ları bırakarak gösterim sağlıyoruz.

 

