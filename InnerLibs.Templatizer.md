# InnerLibs.Templatizer - Criando conteúdo dinâmico com poucas linhas de código

## Introdução

É um conjunto de classes e métodos que permitem a criação de conteúdo HTML dinâmico utilizando arquivos HTML estáticos e comandos SQL.

### Classes
 - **TemplateBuilder:** Classe Responsável pelo processamento dos Templates.
 - **Template:** Possui duas funções, a primeira é preparar múltiplas instruções SQL para o `TemplateBuilder` processar, a outra é trazer todos os resultados processados do `TemplateBuilder`
 - **TemplateList:** é o resultado final do `TemplateBuilder` com todos os resultados do comando SQL processados e apresentados dentro do template especificado.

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

#### Opção 2 -  Resources 

> importe o namespace `System.Reflection.Assembly`

Neste método é necessário alterar a propriedade `Build Action` de todos os arquivos HTML que serão templates para `Embedded Resource`

VB.NET
```vb

Dim conexao as DataBase = DataBase.Create(Of SqlConnection)("ConnectionString")

Dim builder as new TemplateBuilder(conexao,Assembly.GetExecutingAssembly())

```
Csharp
```cs
DataBase conexao = DataBase.Create<SqlConnection>("ConnectionString");
TemplateBuilder builder = new TemplateBuilder(conexao,Assembly.GetExecutingAssembly());

```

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



> Considere a tabela e o template abaixo:

|USU_ID|USU_NOME|
|--|----|
|1|Zonaro|
|2|Igor|
|3|Luana|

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
```vb

string html = builder.LoadQuery("SELECT USU_ID, USU_NOME FROM Usuarios","arquivo_template.html","USU_NOME").BuildHtml()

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

> Reparou que a ordem está diferente da tabela? Isso é porque especificamos a coluna `USU_NOME` como ordenador do método `LoadQuery`. O conteúdo da tag `head` é adicionado sempre após o conteúdo do `body` para evitar erros de carregamento JavaScript.

#### Adicionando Varios templates diferentes a mesma `TemplateList`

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
