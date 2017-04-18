# InnerLibs.DataBase - Conexões com banco de dados diversos de maneira facilitada
### Usando Conex&otilde;es Gen&eacute;ricas

##### Com a nossa classe `DataBase`, voce pode criar conexões com SQL Server, Microsoft Access, Oracle, MySQL e até Planilhas de Excel. 

####

| Objeto     | Namespace               | Connection      | DataReader      | Observações                                                                                                                    |
|------------|-------------------------|-----------------|-----------------|--------------------------------------------------------------------------------------------------------------------------------|
| Excel      | System.Data.OleDb       | OleDbConnection | OleDbDataReader |                                                                                                                                |
| Access     | System.Data.OleDb       | OleDbConnection | OleDbDataReader |                                                                                                                                |
| Oracle     | System.Data.Odbc        | OdbcConnection  | OdbcDataReader  |                                                                                                                                |
| MySQL      | System.Data.MysqlClient | MysqlConnection | MysqlDataReader | Nescessita adcionar a  DLL  [System.Data.MySQLClient](https://dev.mysql.com/downloads/connector/net/6.9.html) como referência. |
| SQL Server | System.Data.SqlClient   | SqlConnection   | SqlDataReader   |                                                                                                                                |

#### Visual Basic
```vb
Dim conexao as DataBase = DataBase.Create(Of SqlConnection)("ConnectionString")
Dim reader as DataBase.Reader = conexao.RunSQL("SELECT * FROM TABLE")
 
While reader.Read
    Console.Write(reader("Coluna"))
End While
```
#### CSharp
```c#
DataBase<SqlConnection> conexao = DataBase.Create<SqlConnection>("ConnectionString");
DataBase.Reader = conexao.RunSQL("SELECT * FROM TABLE");

while (reader.Read()) {
	Console.Write(reader["Coluna"]);
}
```

> Após executar um comando SQL, o método RunSQL cria um `DataBase.Reader` que funciona de maneira semelhante aos `DataReader`s comuns, porém eles são estáticos e podem ser lidos mesmo após a conexão ser fechada (isso é feito automaticamente após o comando ser executado)


### Upload de Arquivos
#### O método RunSQL também permite o envio de arquivos (`bytes[]`) para o banco de dados (campo do tipo `varbinary` ou `blob`)

#### Visual Basic
```vb
Dim conexao as DataBase = DataBase.Create(Of SqlConnection)("ConnectionString")
conexao.RunSQL("INSERT INTO TABLE (arquivo) values (@arquivo)","@arquivo", New FileInfo("C:\file.txt").ToBytes())
  
``` 

#### CSharp
```c#
DataBase<SqlConnection> conexao = DataBase.Create<SqlConnection>("ConnectionString");
conexao.RunSQL("INSERT INTO TABLE (arquivo) values (@arquivo)","@arquivo", new FileInfo("C:\file.txt").ToBytes());
```


### Dúvidas sobre como deve ser sua ConnectionString? Consulte esta página:
[ConnectionStrings.com](http://www.connectionstrings.com/)

### Veja o tutorial em VB.NET
[![Tutorial](http://img.youtube.com/vi/GlEF29OKdJk/0.jpg)](https://www.youtube.com/watch?v=GlEF29OKdJk "Tutorial")

# Conversão de HttpRequest em SQL Query
Com a InnerLibs.NET você pode converter a `QueryString` de uma `HttpRequest` em parâmetros de uma `Procedure SQL Server`

### Exemplo Prático:

 Considerando uma `HttpRequest` com a seguinte URL:
##### `http://meusite.com?parametro1=valor1&parametro2=valor2&parametrovazio=` 

#### Visual Basic
```vb 
Dim comandosql as String = Request.ToProcedure("NomeProcedure")
Console.Write(comandosql) '"EXEC NomeProcedure @parametro1='valor', @parametro2='valor2', @parametrovazio=NULL"

'Agora é só executar o comando
```

#### Csharp
```csharp 
string comandosql = Request.ToProcedure("NomeProcedure");
Console.Write(comandosql); //"EXEC NomeProcedure @parametro1='valor', @parametro2='valor2', @parametrovazio=NULL"

//Agora é só executar o comando
```

Você também pode especificar quais parâmetros da URL você quer pegar 

#### Visual Basic
```vb 
Dim comandosql as String = Request.ToProcedure("NomeProcedure","parametro2","parametrovazio")
Console.Write(comandosql) '"EXEC NomeProcedure @parametro2='valor2', @parametrovazio=NULL"

'Agora é só executar o comando
```

#### Csharp
```csharp
string comandosql = Request.ToProcedure("NomeProcedure","parametro2","parametrovazio");
Console.Write(comandosql); //"EXEC NomeProcedure @parametro2='valor2', @parametrovazio=NULL"

//Agora é só executar o comando
```
