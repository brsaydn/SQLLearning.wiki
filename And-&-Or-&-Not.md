`Select * From Products Where SupplierId = 4 or SupplierId = 17` -- **or** komutu Supplier ID si 4 veya 17 olanları getirir and ile farkı birini bulamaması halinde diğerini getirir.

`Select * From Products Where not CategoryID = 3` -- **not** komutu olumsuz durumlar için kullanılır, örnekte kategori Id si 3 olan kayıtlar listelenmez.

`Select * From Products Where not CategoryId = 3 and QuantiyPerUnit = "30 Bowers" or QuantiyPerUnit = "2 kg box"` -- **not , and , or** fonksiyonlarının beraber kullanıldığı bu sorguda Products tablosunda categoryId si 3 olanlar listelenmez ve QuantityPerUnit değeri 30 Bowers olanlar veya 2 kg box olanlar lislenir.