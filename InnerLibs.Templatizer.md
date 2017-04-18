# InnerLibs.Templatizer - Criando conteúdo dinâmico com poucas linhas de código

## Introdução

É um conjunto de classes e métodos que permitem a criação de conteúdo HTML dinâmico utilizando arquivos HTML estáticos e comandos SQL.

### Classes
 - **TemplateBuilder:** Classe Responsável pelo processamento dos Templates.
 - **Template:** Possui duas funções, a primeira é preparar múltiplas instruções SQL para o `TemplateBuilder` processar, a outra é trazer todos os resultados processados do `TemplateBuilder`
 - **TemplateList:** é o resultado final do `TemplateBuilder` com todos os resultados do comando SQL processados e apresentados dentro do template especificado.

## Aplicação

### Opção 1 -  Conexão com o Banco e Pasta de Templates

Antes de instanciar um `TemplateBuilder` é necessário configurar uma conexão com o banco usando `InnerLibs.DataBase`

VB.NET
```vb

Dim conexao as DataBase = DataBase.Create(Of SqlConnection)("ConnectionString")
Dim templates as new DirectoryInfo("/caminho/para/pasta") 

```
Csharp
```cs
DataBase conexao = DataBase.Create<SqlConnection>("ConnectionString");
DirectoryInfo templates = new DirectoryInfo("/caminho/para/pasta");

```
