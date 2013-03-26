O dataPager é o objeto de paginação do sistema. A declaração básica dele é:

```
$pager = new dataPager($paginaAtual, $recordsPorPagina, $Conexao, $tabela, $where);
```

Onde:

* `$paginaAtual`: é a página atual, iniciará com 0;
* `$recordsPorPagina`: a quantidades de registros por página;
* `$Conexao`: a conexão atual, apenas passar $Conexao.
* `$tabela`: a tabela que receberá a ser paginada;
* `$where`: o filtro que está sendo executado na consulta principal.

## Exemplo de uso

```
<?php
require_once '../../jquerycms/config.php';
$where = '';

$paginaAtual = 0;
if (isset($_REQUEST['page']))
    $paginaAtual = $_REQUEST['page'];

$pager = new dataPager($paginaAtual, 5, $Conexao, 'categoria', $where);

$dados = dbCategoria::ObjsList($Conexao, $where, "", $pager->getLimit());

foreach ($dados as $obj) {
    echo $obj->getCod() . "<br>";
}

echo $pager->getPager();
```

Explicação do código:

```
$paginaAtual = 0;
if (isset($_REQUEST['page']))
    $paginaAtual = $_REQUEST['page'];
```

Define uma variável com a página atual igual a zero. Caso possua uma querystring com page, define o valor da pagina atual.

```
$pager = new dataPager($paginaAtual, 5, $Conexao, 'categoria', $where);
```

Cria um novo paginador, passando por parâmetro a página atual, 5 itens por página, a $Conexao, a tabela a ser paginada (categoria) e o filtro atual, neste caso está vazio - mas poderia ser um dataFilter.

```
$dados = dbCategoria::ObjsList($Conexao, $where, "", $pager->getLimit());

foreach ($dados as $obj) {
    echo $obj->getCod() . "<br>";
}
```

Faz uma consulta a tabela Categoria e atribui a $dados, então um loop em dados e imprime o código de cada registro.

```
echo $pager->getPager();
```

Imprime o paginador.

## Url Reescrita - linkTemplate

Caso a sua página possua a url reescrita, pode-se definir a linkTemplate do paginador. Por exemplo se a sua url for:

> http://.../categoria/pagina/1 <br />
> http://.../categoria/pagina/2

Basta definir: `$pager->linkTemplate = "/categoria/pagina/[page]";`. Exemplo:

```
$pager = new dataPager($paginaAtual, 1, $Conexao, 'categoria', $where);
$pager->linkTemplate = "/categoria/pagina/[page]";
```