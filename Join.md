**// Join**

`Select * From Products as p Join Categories as c on p.CategoryID = c.CategoryID` --**Join** fonksiyonu kullanımı öncelikle **as** parametresi ile tablolara birer alias veriyoruz örnekte Products tablosuna p Categories tablosuna c aliası verildi, devamında **on** parametresi ile verdiğimiz aliasları belirterek Products tablosunun CategoryID alanı ile Categories tablosunun CategoryID alanını eşitleyerek Join işlemini yapıyoruz. Bu şekilde iki tabloyu tüm alanlarıyla birleşik görüntüsünü elde ederiz.

`* Select c.CategoryID, c.CategoryName, p.ProductID, p.ProductName, p.UnitPrice `
`*         From Products as p`
`*         Join Categories as c `
`*         on c.CategoryID = p.CategoryID`

--Üstte tüm kolonları birleştirdiğimiz örnekte bu sefer sadece istediğimiz field ları filtreleyerek gösterim sağlıyoruz.

**// Inner Join**

`* Select c.CategoryID, c.CategoryName, p.ProductID, p.ProductName, p.UnitPrice `
`*         From Products as p`
`*         Inner Join Categories as c `
`*         on c.CategoryID = p.CategoryID`

--Inner Join ile Join aynı sonucu verir.

**// Left Join**

`* Select c.CategoryID, c.CategoryName, p.ProductID, p.ProductName, p.UnitPrice `
`*         From Products as p`
`*         Inner Join Categories as c `
`*         on c.CategoryID = p.CategoryID`
--Left Join ile önce verilen tablo baz alınarak görüntüleme yapılır, bu örnekte Products tablosu baz alınarak kayıtlar listelenir.

**// Right Join**

`*Select c.CategoryID, c.CategoryName, p.ProductID, p.ProductName, p.UnitPrice*`
        `*From Products as p*`
        `*Right Join Categories as c*`
        `*on c.CategoryID = p.CategoryID*`
--Bu örnekte Right Join ile Categories tablosu baz alınarak kayıtlar listelenir.