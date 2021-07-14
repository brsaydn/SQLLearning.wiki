`using System;`
`using System.Data.SqlClient;`

`namespace App1`
`{`
    `class Program`
    `{`
        `static void Main(string[] args)`
        `{`
            
          `GetAllProcuts();`
  
        `}`

        `static void GetAllProcuts()`
        `{`
            `using(var connection = GetSqlConnection())`
            `{`
                `try`
                `{`
                    `connection.Open();`
                    `Console.WriteLine("bağlantı sağlandı");`
                `}`
                `catch(Exception e)`
                `{`
                    `Console.WriteLine(e.Message);`
                `}`
                `finally`
                `{`
                    `connection.Close();`
                `}`
            `}`

        `}`


        `static SqlConnection GetSqlConnection()`
        `{`
            `string connectionString = @"Data Source=UE160722;Initial Catalog=TESTDB;Integrated Security=SSPI;";     `

            `//driver, provider`
        
            `return new SqlConnection(connectionString);`

        `}`

    `}`
`}`
