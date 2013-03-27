A dataClass é a classe de manipulação direta ao banco de dados. Para cada tabela serão criados dois arquivos:

* /jquerycms/dataClass/dbTabela.php
* /jquerycms/dataClass/base/dbaseTabela.php

O arquivo dbaseTabela possuirá uma classe com o mesmo nome do seu arquivo. Ela será responsável pela funções principais de acesso ao banco de dados. **Esse arquivo não deve ser alterado**. Isso se deve ao fato de que re-gerações de código permitirão que esse arquivo seja sobrescrito sem a necessidade de Diferenciar os arquivos.

O dbTabela, também ontem uma classe chamada dbTabela, e estende o dbaseTabela, por isso **Todas as alterações necessárias as funções de acesso ao banco de dados devem ser feitas neste arquivo**.

## Alterações nas classes de banco de dados

A arquitetura do jquerycms possui as seguintes camadas:

* Frontend/Admin ->
* Objetos ->
* dbTabela ->
* dbaseTabela

O melhor lugar para realizar as alterações é na **dbTabela**, pois, permitirá manipular funções diretas do banco de dados e as manipulações através dos objetos.

Nesse arquivo, com o Netbeans pode-se acessar o menu Código Fonte >  Inserir código (Alt+Insert) > Substituir & Método de Implementação, esse recurso permite facilmente sobrescrever os métodos da classe dbaseTabela.

## Exemplo de alteração da dbTabela para inserir e editar

Supondo a tabela categoria, com cod (int primary auto-increment), titulo (var char 255) e dessa vez o **titulo_url (var char 255)**. Como nossa regra de negócios o último campo deve ser convertido para url - trocando-se espaços por hífen, acentos por suas letras correspondentes sem acentos, etc.  

Bastaria acessar o arquivo dbCategoria e sobrescrever a função Insert e Update. Observe que para esse caso não é necessário escrever a sobreposição - o código para funções inserir, editar, deletar já é criado por padrão. Portanto as alterações ao arquivo dbCategoria ficariam assim:

```
    public static function Inserir($Conexao, $titulo, $titulo_url, $die = false) {
        $titulo_url = toRewriteString($titulo);

        return parent::Inserir($Conexao, $titulo, $die);
    }

    public static function Update($Conexao, $cod, $titulo, $titulo_url, $die = false) {
        $titulo_url = toRewriteString($titulo);

        return parent::Update($Conexao, $cod, $titulo, $die);
    }
```

## Exemplo de alteração da dbTabela para deletar

Agora imaginemos que possuímos uma tabela noticias, esta possui um campo categoria. `noticia.categoria` possui uma associação com a tabela `categoria.cod`. Ou seja, ao tentar excluir uma categoria iremos ter um erro.

Para isso pode-se simplesmente alterar a função dbCategoria::Deletar.

```
    public static function Deletar($Conexao, $cod) {
        /*$obj = new objCategoria($Conexao);
        $obj->loadByCod($cod);
        
        */
        
        $where_noticia = new dataFilter(dbNoticia::_categoria, $cod);
        dbNoticia::DeletarWhere($Conexao, $where);
        
        return parent::Deletar($Conexao, $cod);
    }
```

Infelizmente apenas com a análise ao banco de dados não é possível definir quais são as associações que devem ser excluídas, por isso, é necessária essa intervenção manual.

Observe também que existe comentado um objCategoria em `/*$obj.../*` ele está ali para simplificar tarefas. Por isso quando precisar de um objeto basta descomentar o código.