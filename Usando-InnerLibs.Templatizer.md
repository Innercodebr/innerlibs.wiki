# Usando InnerLibs.Templatizer

## Introdução

É um conjunto de classes e métodos que permitem a criação de conteúdo HTML dinâmico utilizando arquivos HTML estáticos e comandos SQL.

### Classes
 - **TemplateBuilder:** Classe Responsável pelo processamento dos Templates.
 - **Template:** Possui duas funções, a primeira é preparar múltiplas instruções SQL para o `TemplateBuilder` processar, a outra é trazer todos os resultados processados do `TemplateBuilder`
 - **TemplateList:** é o resultado final do `TemplateBuilder` com todos os resultados do comando SQL processados e apresentados dentro do template especificado.

## Aplicação

### Conexão com o Banco

Antes de instanciar um `TemplateBuilder` é nescessário configurar uma conexão com o banco

