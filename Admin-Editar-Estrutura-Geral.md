Antes de ler este tutorial é interessante ler [Admin Inserir Estrutura Geral](https://github.com/joaoverissimo/jquery-cms-2/wiki/Admin-Inserir-Estrutura-Geral).

Manteremos o exemplo da tabela Categoria que possui apenas cod (int primary auto-increment) e titulo (var char 255).

```
Fncs_ValidaQueryString("cod", "index.php");
```

Faz a validação da querystring cod `(editar.php?cod=1)`, caso não seja válido, redireciona para index.php.

```
$registro = new objCategoria($Conexao, true);
$registro->loadByCod($_GET["cod"]);
```

Instância um novo objeto do tipo Categoria e carrega pelo código enviando o valor de `$_GET["cod"]`.

```
//POST
if (count($_POST) > 0) {
    $registro->setTitulo(issetpost('titulo'));
    
    try {
        $exec = $registro->Save();

        if ($exec && $adm_tema != 'branco') {
            header("Location: index.php");
        } else {
            $msg = fEnd_MsgString("O registro foi salvo.$fEnd_closeTheIFrameImDone", 'success');
        }
    } catch (jquerycmsException $exc) {
        $msg = fEnd_MsgString("Ocorreram problemas ao inserir o registro.", 'error', $exc->getMessage());
    }
}
```

O processo é idêntico ao de inserir, isso deve-se ao uso de objetos que permite `$obj->setCampo` e de `$obj->Save()`.

```
//FORM
$form = new autoform2();
//[..]
$form->text(__('categoria.titulo'), 'titulo', $registro->getTitulo(), 1);
//[..]
$form->end();
?>
```

Observe que o valor do campo é recebido através de `$registro->getTitulo()`. 

Veja mais sobre [Auto form](https://github.com/joaoverissimo/jquery-cms-2/wiki/Auto-form)

O resto da página torna-se muito semelhante a inserir.

## O código completo da página criada:
```
<?php
//REQUIRE e VALIDA PÁGINA
require_once '../../jquerycms/config.php';
require_once '../lib/admin.php';

$msg = "";
Fncs_ValidaQueryString("cod", "index.php");

//CONEXÃO E VALORES
$registro = new objCategoria($Conexao, true);
$registro->loadByCod($_GET["cod"]);
    
//POST
if (count($_POST) > 0) {
    $registro->setTitulo(issetpost('titulo'));
    
    try {
        $exec = $registro->Save();

        if ($exec && $adm_tema != 'branco') {
            header("Location: index.php");
        } else {
            $msg = fEnd_MsgString("O registro foi salvo.$fEnd_closeTheIFrameImDone", 'success');
        }
    } catch (jquerycmsException $exc) {
        $msg = fEnd_MsgString("Ocorreram problemas ao inserir o registro.", 'error', $exc->getMessage());
    }
}

//FORM
$form = new autoform2();
$form->start("cadastro","","POST");
    
$form->text(__('categoria.titulo'), 'titulo', $registro->getTitulo(), 1);

    
$form->send_cancel("Salvar", $cancelLink);
$form->end();
?><!DOCTYPE HTML>
<html>
    <head>
        <title><?php echo __('table_categoria');?> - Editar</title>

        <?php include '../lib/masterpage/head.php'; ?>
        <?php echo $form->getHead(); ?>
    </head>
    <body>        
        <?php include '../lib/masterpage/header.php'; ?>

        <div class="main">
            <div class="inner">
                <div class="page-header">
                    <h3><?php echo __('table_categoria');?> <small>Editar</small></h3>
                </div>
                
                <?php echo $msg; ?>
                <?php echo $form->getForm(); ?>
            </div>
        </div>
        <?php include '../lib/masterpage/footer.php'; ?>
    </body>
</html>
```