# InnerLibs.Templatizer - Criando conteúdo dinâmico com poucas linhas de código

## Introdução

É um conjunto de classes e métodos que permitem a criação de conteúdo HTML dinâmico utilizando arquivos HTML estáticos e comandos SQL.

### Classes
 - **TemplateBuilder:** Classe Responsável pelo processamento dos Templates.
 - **Template:** Possui duas funções, a primeira é preparar múltiplas instruções SQL para o `TemplateBuilder` processar, a outra é trazer todos os resultados processados do `TemplateBuilder`
 - **TemplateList:** é o resultado final do `TemplateBuilder` com todos os resultados do comando SQL processados e apresentados dentro do template especificado.

## Aplicação

### Instanciando um TemplateBuilder

> Antes de instanciar um `TemplateBuilder` é necessário configurar uma conexão com o banco usando `InnerLibs.DataBase`

#### Opção 1 -  Pasta de Templates

VB.NET
```vb

Dim conexao as DataBase = DataBase.Create(Of SqlConnection)("ConnectionString")
Dim pasta as new DirectoryInfo("/caminho/para/pasta") 

Dim builder as new TemplateBuilder(conexao,pasta)

```
Csharp
```cs
DataBase conexao = DataBase.Create<SqlConnection>("ConnectionString");
DirectoryInfo templates = new DirectoryInfo("/caminho/para/pasta");

TemplateBuilder builder = new TemplateBuilder(conexao,pasta);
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
> Tudo o que estiver fora da tag `Body` e da tag `head` será ignorado pelo `TemplateBuilder`


 

### Gerando o HTML

##### Para gerar o HTML a partir de um único template, basta fazer o seguinte:

VB.NET
```vb

Dim html as String = builder.Build("SELECT * FROM TABELA","arquivo_template.html").ToString()

```

Csharp
```cs

string html = builder.Build("SELECT * FROM TABELA","arquivo_template.html").ToString()

```
##### Caso precise utilizar mais de um template pai, passe varios `Template`s como parâmetro da função `Build`:

VB.NET
```vb

Dim t1 as new Template("SELECT * FROM TABELA1","arquivo_template_1.html")

Dim t2 as new Template("SELECT * FROM OUTRATABELA","arquivo_template_etc.html")

Dim html as String = builder.Build(t1,t2).ToString()

```

Csharp
```cs

Template t1 = new Template("SELECT * FROM TABELA1", "arquivo_template_1.html");

Template t2 = new Template("SELECT * FROM OUTRATABELA", "arquivo_template_etc.html");

string html = builder.Build(t1, t2).ToString();

```
