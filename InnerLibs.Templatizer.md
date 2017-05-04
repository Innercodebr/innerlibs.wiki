# InnerLibs.Templatizer - Criando conteúdo dinâmico com poucas linhas de código

## Introdução

É um conjunto de classes e métodos que permitem a criação de conteúdo HTML dinâmico utilizando arquivos HTML estáticos e comandos SQL.

### Classes
 - **Templatizer:** Classe Responsável pelo processamento dos Templates.
 
    #### Propriedades
     - **DataBase**: uma `InnerLibs.DataBase` responsável pelo processamento das Querys SQL.
     - **TemplateDirectory:** um `DirectoryInfo` que representa o diretório onde estão guardados os templates HTML
     - **ApplicationAssembly:** `Assembly` onde estão compilados os arquivos HTML (Resources) que serão utilizados como template.
    #### Construtores

     - **Templatizer(InnerLibs.DataBase,DirectoryInfo):** Configura um `Templatizer` utilizando uma `InnerLibs.DataBase` e um diretório com os arquivos de templates.
     - **Templatizer(InnerLibs.DataBase,Reflection.Assembly):** Configura um `Templatizer` utilizando uma `InnerLibs.DataBase` e um `Assembly` onde os arquivos HTML estão armazenados como Resources.
     - **Templatizer(InnerLibs.DataBase):** Configura um `Templatizer` utilizando uma `InnerLibs.DataBase`. Neste construtor o `Templatizer` herda automaticamente o mesmo `Assembly` do `InnerLibs.DataBase`.

    #### Métodos

    - **LoadQuery(SQlQuery,TemplateFile,OrderByColumn):** Processa uma query SQL e retorna um `TemplateList` com os resultados.
    - **LoadFile(SqlFile,TemplateFile,OrderByColumn):** Processa um arquivo SQL e retorna um `TemplateList` com os resultados.
    - **LoadTemplates(Templates[]):** Processa uma série de `Templates` e retorna uma única `TemplateList` com os resultados.
    - **GetTemplateList():** Retorna uma `TemplateList` com os templates encontrados.
    - **GetTemplateFileContent(TemplateName):** Retorna o conteúdo estático de um arquivo de Template.
    
- **Template:** Possui duas funções, a primeira é preparar múltiplas instruções SQL para o `Templatizer` processar, a outra é trazer todos os resultados processados do `Templatizer`
 
    ### Propriedades 
    -  **Data:**  É um `Dictionary` com os valores extraidos de uma linha do Banco de Dados. 
    -  **Content:** Conteúdo estático do template.
    -  **TemplateFile:** Nome do arquivo .html e .sql usado nesse template.
    -  **SQLQuery:** Query SQL que originou este template.
    -  **OrderByColumn:** Nome da coluna utilizada como ordenador da `TemplateList` a qual pertence este template.
    -  **Order:** Valor extraido da coluna especificada em `OrderByColumn` que está armazenado na propriedade `Data` deste template.

    #### Construtores
    - **Template(SQLQuery,TemplateFile,OrderByColumn):** Cria uma instrução de processamento de `Template`. Utilizado para gerar `TemplateList`s com templates diferentes.



 - **TemplateList:** é o resultado final do `Templatizer` com todos os resultados do comando SQL processados e aplicados nos templates especificados.
   
   ### Propriedades
    - 

### Atributos da Tag Template

 - **data-sqlquery:** é a query SQL que será processada para este template. Não deve ser usado em conunto com `data-sqlfile`.
 - **data-sqlfile:** é o arquivo com o comando SQL que será processado para este template. Não deve ser usado em conunto com `data-sqlquery`.
 - **data-sqlparameters:** são parâmetros adicionais que serão passados para a query durante seu carregamento. Deve estar no formato de`QueryString` (&param1=value1&param2=value2). Recomenda-se o uso junto com o `data-sqlfile`.
 - **data-filename:** é o arquivo HTML externo que contém o conteúdo que será processado para este template. o Uso deste atributo é opcional, já que normalmente utiliza-se o conteúdo da tag `template`. Recomenda-se o uso deste atributo se o conteúdo da tag `template` ficar muito extenso.
 - **data-orderbycolumn:** define qual coluna da query SQL será utilizada como condição de ordem.
 
## Aplicação

### Instanciando um Templatizer


> Antes de instanciar um `Templatizer` é necessário configurar uma conexão com o banco usando `InnerLibs.DataBase`

#### Opção 1 -  Pasta de Templates

VB.NET
```vb

Dim conexao as DataBase = DataBase.Create(Of SqlConnection)("ConnectionString")
Dim pasta as new DirectoryInfo("/caminho/para/pasta") 

Dim builder as new Templatizer(conexao,pasta)

```
Csharp
```cs
DataBase conexao = DataBase.Create<SqlConnection>("ConnectionString");
DirectoryInfo templates = new DirectoryInfo("/caminho/para/pasta");

Templatizer builder = new Templatizer(conexao,pasta);
```

#### Opção 2 - HTML Resources 

> importe o namespace `System.Reflection.Assembly`

Neste método é necessário alterar a propriedade `Build Action` de todos os arquivos HTML que serão templates para `Embedded Resource`

VB.NET
```vb

Dim conexao as DataBase = DataBase.Create(Of SqlConnection)("ConnectionString")
Dim builder as new Templatizer(conexao,Assembly.GetExecutingAssembly())

```
Csharp
```cs
DataBase conexao = DataBase.Create<SqlConnection>("ConnectionString");
Templatizerbuilder = new Templatizer(conexao,Assembly.GetExecutingAssembly());

```
> Se sua instancia de `Innerlibs.DataBase` possuir um `Assembly` Configurado, não é necessário passar o segundo parametro para o construtor.



### Criando o Template HTML

Crie um arquivo HTML simples com a estrutura abaixo:

```html

<head></head>
<body></body>

```
> Tudo o que estiver fora da tag `Body` e da tag `head` será ignorado pelo `Templatizer`

> A tag `head` fica responsável por guardar JavaScript e CSS específicos deste template, a tag `body` guarda a estrutura base que será aplicada em cada resultado da Query SQL

#### Aplicando os resultados no Template

Utilize duas vezes o caractere `#`  para demarcar os **nomes da colunas** usadas na sua query SQL no template. Estes valores serão subistituidos pelo valor do resultado:



 Considere a tabela e o template abaixo:

|USU_ID|USU_NOME|
|--|----|
|1|Zonaro|
|2|Igor|
|3|Luana|


**arquivo_template.html**
```html

<head> 
   <script> function abrir(id){ alert(id); } </script>
</head>
<body>
    <div>
       <button onclick='abrir(##ID##)'>##NOME##</button>
    </div>
</body>


```
Após executar o comando abaixo:

VB.NET
```vb

Dim html as String = builder.LoadQuery("SELECT USU_ID, USU_NOME FROM Usuarios","arquivo_template.html","USU_NOME").BuildHtml()

```
Csharp
```cs

string html = builder.LoadQuery("SELECT USU_ID, USU_NOME FROM Usuarios","arquivo_template.html","USU_NOME").BuildHtml();

```
Teremos o seguinte resultado:

```html
 
    <div>
       <button onclick='abrir(2)'>Igor</button>
    </div>
    <div>
       <button onclick='abrir(3)'>Luana</button>
    </div>
    <div>
       <button onclick='abrir(1)'>Zonaro</button>
    </div>
    <script> function abrir(id){ alert(id); } </script>


```

> Reparou que a ordem está diferente da tabela? Isso é porque especificamos a coluna `USU_NOME` como ordenador do método `LoadQuery`.

> O conteúdo da tag `head` é adicionado sempre após o conteúdo do `body` para evitar erros de carregamento JavaScript.

#### Adicionando varios templates diferentes a mesma `TemplateList`

##### Caso precise utilizar mais de um template pai, passe varios `Template`s como parâmetro da função `LoadTemplates`:

VB.NET
```vb

Dim t1 as new Template("SELECT * FROM TABELA1","arquivo_template_1.html")

Dim t2 as new Template("SELECT * FROM OUTRATABELA","arquivo_template_etc.html")

Dim html as String = builder.LoadTemplates(t1,t2).BuildHtml()

```

Csharp
```cs

Template t1 = new Template("SELECT * FROM TABELA1", "arquivo_template_1.html");

Template t2 = new Template("SELECT * FROM OUTRATABELA", "arquivo_template_etc.html");

string html = builder.Build(t1, t2).ToString();

```
#### Templates Aninhados

Em alguns casos, vamos precisar executar uma segunda query SQL para cada resultado da primeira query e aplicar um segundo template como parte do primeiro template:

> Considere o template e as tabelas Estado e Cidade abaixo:

Estado 

|EST_ID|EST_NOME|
|------|--------|
|1|SP|
|2|RJ|
|3|DF|

Cidade

|CID_ID|CID_NOME|EST_ID|
|------|--------|------|
|1|Rio de Janeiro|2|
|2|Brasilia|3|
|3|São Paulo|1|

> Utilize a tag `template` exatamente na posição onde o template aninhado deverá ser inserido. Adicione o atributo `data-templatefile` para especificar qual arquivo html será utilizado e `data-sqlfile` para qual arquivo SQL que será processado. Caso queira utilizar SQL inline, basta colocar a query dentro do atributo `data-sqlquery`:


**Template de Estado** - Estado.html
```html

<head>  
</head>
<body>
     <h1>##EST_NOME##</h1>
    <ul>
      <template data-templatefile="Cidade.html" data-sqlquery="SELECT CID_NOME FROM Cidade WHERE EST_ID = ##EST_ID##"> </template>
    </ul>
</body>

```

**Template de Cidade** - Cidade.html
```html

<head>  
</head>
<body>      
    <li>
      ##CID_NOME##
    </li>
</body>


```
Após executar o comando abaixo:

VB.NET
```vb

Dim html as String = builder.LoadQuery("SELECT EST_ID, EST_NOME FROM Estado","Estado.html","EST_NOME").BuildHtml()

```
Csharp
```cs

string html = builder.LoadQuery("SELECT EST_ID, EST_NOME FROM Estado","Estado.html","EST_NOME").BuildHtml();

```
Teremos o seguinte resultado:

```html

<head>  
</head>
<body>
     <h1>DF</h1>
     <ul>
        <li>Brasilia</li>
     </ul>
     <h1>RJ</h1>
     <ul>
        <li>Rio de Janeiro</li>
     </ul>
     <h1>SP</h1>
     <ul>
        <li>São Paulo</li>
     </ul>
</body>

```

> Os templats também podem ser Inline. Bta colocar o conteúdo dentro da tag `template` e remover o atributo `data-templatefile`:

**Template de Estado com Cidade Inline** - Estado.html
```html

<head>  
</head>
<body>
     <h1>##EST_NOME##</h1>
    <ul>
      <template data-sqlquery="SELECT CID_NOME FROM Cidade WHERE EST_ID = ##EST_ID##">
         <li>##CID_NOME##</li>
      </template>
    </ul>
</body>

```


---


## Utilizando o Modo Completo - HTML Resources + DataBase Resources

> importe o namespace `System.Reflection.Assembly`

Neste método é necessário alterar a propriedade `Build Action` de todos os arquivos HTML e SQL que serão templates para `Embedded Resource`.

Crie um objeto `Templatizer` utilizando a função `Create`

VB.NET
```vb

Dim Engine as Templatizer = Templatizer.Create(Of SqlConnection)("ConnectionString",Assembly.GetExecutingAssembly())


```

CSharp
```cs

Templatizer Engine = Templatizer.Create<SqlConnection>("ConnectionString",Assembly.GetExecutingAssembly());

```

Crie 2 arquivos para o template, um `.html` e outro `.sql`. Ambos devem ter o mesmo nome e estar no mesmo diretório (ou `Assembly` se estiver utilizando `Embbed Resources`).

 - arquivo_template.html
 - arquivo_template.sql


Agora utilize o objeto `Templatizer` que você definiu para processar o template utilizando apenas seu nome:

VB.NET
```vb

Dim html as String = Engine("html_template").BuildHtml() 

```

Csharp
```cs

string html = Engine("html_template").BuildHtml();

```



