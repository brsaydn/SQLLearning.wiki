`using Oracle.DataAccess.Client;`
 
`namespace Tahakkuk`
`{`
`public partial class Form1 : Form`
`{`
`OracleConnection OracleConnection1;`
`OracleCommand OracleCommand1;`
 
`public Form1()`
`{`
`InitializeComponent();`
 
`this.baglan();`
`this.verGetir();`
`}`
 
`public bool baglan()`
`{`
`try`
`{`
`OracleConnection1 = new OracleConnection();`
`OracleConnection1.ConnectionString = "Data Source=(DESCRIPTION=(ADDRESS_LIST=(ADDRESS=(PROTOCOL=TCP)(HOST=HOSTUMUZ)(PORT=PORTUMUZ)))(CONNECT_DATA=(SERVER=DEDICATED)(SERVICE_NAME=SIDMIZI)));User Id=KULLANICIADIMIZ;Password=ŞİFREMİZ;";`
`OracleConnection1.Open();`
 
`return true;`
`}`
`catch (Exception)`
`{`
`return false;`
`}`
`}`
 
`private void verGetir()`
`{`
`string query = "SELECT ID FROM kullanici WHERE id=1";`
 
`OracleCommand1 = new OracleCommand(query);`
`OracleCommand1.Connection = this.OracleConnection1;`
`OracleCommand1.CommandType = CommandType.Text;`
 
`try`
`{`
`OracleDataReader OracleDataReader1 = OracleCommand1.ExecuteReader();`
 
`if (OracleDataReader1.Read())`
`{`
`string enes = OracleDataReader1.GetDecimal(0).ToString();`
`}`
`}`
`catch (Exception ex)`
`{`
`Console.WriteLine(ex.ToString());`
`}`
`}`
`}`
`}`