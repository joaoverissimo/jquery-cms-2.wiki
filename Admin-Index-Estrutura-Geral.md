Tomemos como exemplo a tabela Categoria que possui apenas cod (int primary auto-increment) e titulo (var char 255).

```
//Lista os dados
$where = '';
//$where = new dataFilter('categoria.cod', 0, dataFilter::op_different);
```

Cria um objeto de consulta em branco. Observe que comentado está a criação de um dataFilter, que filtra categoria.cod diferente de zero, ele seria renderizado em SQL: `WHERE categoria.cod <> 0`. Se for precisar de um filtro, basta descomentar essa linha. Mais sobre [DataFilter](https://github.com/joaoverissimo/jquery-cms-2/wiki/DataFilter).

```
$orderBy = new dataOrder('categoria.cod', 'desc');
```

Cria um dataOrder com categorias descendentes. Seria renderizado em SQL: `ORDER BY categoria.cod DESC`. Mais sobre [DataOrder](https://github.com/joaoverissimo/jquery-cms-2/wiki/DataOrder).

```
$paginaAtual = 0;
if (isset($_REQUEST['page']))
    $paginaAtual = $_REQUEST['page'];
```

Define a variável página atual igual a 0, caso possua a querystring atribui o valor da querystring para a $paginaAtual.

```
$pager = new dataPager($paginaAtual, 15, $Conexao, 'categoria', $where);
//$pager = new dataPager($paginaAtual, $recordsPorPagina, $Conexao, $tabela, $where);
```

Cria um novo dataPager, com a pagina atual igual a $paginaAtual, 15 itens por página, envia a conexão, tabela e $where. Mais sobre [DataPager](https://github.com/joaoverissimo/jquery-cms-2/wiki/dataPager).

```
$dados = dbCategoria::ObjsList($Conexao, $where, $orderBy, $pager->getLimit());
//$dados = dbCategoria::ObjsList($Conexao, $where, $orderBy, $limit);
```

Cria uma variável dados e atribui: uma consulta ao banco de dados que retornará uma lista de obj. 

Pulemos a estrutura html, para a instrução:

```
<?php
if ($dados !== false) {
    //Template from /adm/categoria/templates/lista.html
    echo dbCategoria::template($dados, 'lista.html');
} else {
    echo "Não existem registros.";
}
?>
```

É verificado se $dados é diferente de false. Se for diferente irá usar a função Template da classe dbCategoria para imprimir conteúdo. Conforme aponta o comentário, esse arquivo estará localizado na pasta `/adm/categoria/templates/lista.html`. Veja mais sobre [Templates](https://github.com/joaoverissimo/jquery-cms-2/wiki/Templates).

Se o valor de $dados seja false, ou seja, se não existirem resultados na consulta ao banco de dados, será impresso na tela que não existem registros.

```
<?php echo $pager->getPager(); ?>
```

Obtêm o paginador e imprime na tela.

## Talvez seja interessante ver também:
* [Admin Inserir Estrutura Geral](https://github.com/joaoverissimo/jquery-cms-2/wiki/Admin-Inserir-Estrutura-Geral)
* [Admin Editar Estrutura Geral](https://github.com/joaoverissimo/jquery-cms-2/wiki/Admin-Editar-Estrutura-Geral)
* [Admin Deletar Estrutura Geral](https://github.com/joaoverissimo/jquery-cms-2/wiki/Admin-Deletar-Estrutura-Geral)
* [Templates](https://github.com/joaoverissimo/jquery-cms-2/wiki/Templates)

## O código fonte completo da página index.php

```
<?php
//REQUIRE E CONEXÃO
require_once '../../jquerycms/config.php';
require_once '../lib/admin.php';
$msg = "";
    

//Lista os dados
$where = '';
//$where = new dataFilter('categoria.cod', 0, dataFilter::op_different);

$orderBy = new dataOrder('categoria.cod', 'desc');

$paginaAtual = 0;
if (isset($_REQUEST['page']))
    $paginaAtual = $_REQUEST['page'];

$pager = new dataPager($paginaAtual, 15, $Conexao, 'categoria', $where);

$dados = dbCategoria::ObjsList($Conexao, $where, $orderBy, $pager->getLimit());
$dados = dbCategoria::ObjsList($Conexao, $where, $orderBy, $limit)
?><!DOCTYPE HTML>
<html>
    <head>
        <title><?php echo __('table_categoria'); ?> - Listar</title>

        <?php include '../lib/masterpage/head.php'; ?>
    </head>
    <body>        
        <?php include '../lib/masterpage/header.php'; ?>

        <div class="main">
            <div class="inner">
                <div class="page-header">
                    <h3><?php echo __('table_categoria'); ?> <small>Listar</small></h3>
                </div>
                
                <div class="btn-toolbar">
                    <a href="inserir.php" class="btn btn-primary"><i class="icon-plus icon-white"></i> Inserir</a>
                    
                    <form class="navbar-form pull-right">
                        <input type="text" id="filtraList" placeholder="Busca rápida...">
                    </form>
                </div>
                
                <?php
                if ($dados !== false) {
                    //Template from /adm/categoria/templates/lista.html
                    echo dbCategoria::template($dados, 'lista.html');
                } else {
                    echo "Não existem registros.";
                }
                ?>
                
                <?php echo $pager->getPager(); ?>
                
            </div>
        </div>
        <?php include '../lib/masterpage/footer.php'; ?>
    </body>
</html>
```