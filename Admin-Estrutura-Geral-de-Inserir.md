O gerador de código irá criar a seguinte estrutura para os formulários inserir.
Tomemos como exemplo a tabela Categoria que possui apenas cod (int primary auto-increment) e titulo (var char 255).
```
<?php
//REQUIRE E CONEXÃO
require_once '../../jquerycms/config.php';
require_once '../lib/admin.php';
$msg = "";
```

Inicia a página, requere o config e as funções do admin. Também define uma $msg para o caso de desejarmos enviar algum texto ao administrador.

```
$registro = new objCategoria($Conexao);
```

Instância um novo objeto do tipo Categoria para a variável `$registro`.

```
//POST
if (count($_POST) > 0) {
    $registro->setTitulo(issetpost('titulo'));
    
    try {
        $exec = $registro->Save();

        if ($exec && $adm_tema != 'branco') {
            header("Location: index.php");
        } else {
            $msg = fEnd_MsgString("O registro foi inserido.$fEnd_closeTheIFrameImDone", 'success');
        }
    } catch (jquerycmsException $exc) {
        $msg = fEnd_MsgString("Ocorreram problemas ao inserir o registro.", 'error', $exc->getMessage());
    }
}
```

O post está posicionado propositalmente acima da criação do formulário. Isso permite persistir os dados dos controles do formulário caso não seja possível salvar.

`$registro->setTitulo(issetpost('titulo'));` Define o Titulo de `$registro` através do valor do `$_POST['titulo']`, a função usada [IssetPost](https://github.com/joaoverissimo/jquery-cms-2/wiki/Fun%C3%A7%C3%B5es---IssetPost-e-IssetPostInteger).
```
//FORM
$form = new autoform2();
$form->start("cadastro","","POST");
    
$form->text(__('categoria.titulo'), 'titulo', $registro->getTitulo(), 1);

    
$form->send_cancel("Salvar", $cancelLink);
$form->end();
?><!DOCTYPE HTML>
<html>
    <head>
        <title><?php echo __('table_categoria');?> - Inserir</title>

        <?php include '../lib/masterpage/head.php'; ?>
        <?php echo $form->getHead(); ?>
    </head>
    <body>        
        <?php include '../lib/masterpage/header.php'; ?>

        <div class="main">
            <div class="inner">
                <div class="page-header">
                    <h3><?php echo __('table_categoria');?> <small>Inserir</small></h3>
                </div>
                
                <?php echo $msg; ?>
                <?php echo $form->getForm(); ?>
            </div>
        </div>
        <?php include '../lib/masterpage/footer.php'; ?>
    </body>
</html>
```

## O código completo da página criada:
```
<?php
//REQUIRE E CONEXÃO
require_once '../../jquerycms/config.php';
require_once '../lib/admin.php';
$msg = "";

$registro = new objCategoria($Conexao);

//POST
if (count($_POST) > 0) {
    $registro->setTitulo(issetpost('titulo'));
    
    try {
        $exec = $registro->Save();

        if ($exec && $adm_tema != 'branco') {
            header("Location: index.php");
        } else {
            $msg = fEnd_MsgString("O registro foi inserido.$fEnd_closeTheIFrameImDone", 'success');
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
        <title><?php echo __('table_categoria');?> - Inserir</title>

        <?php include '../lib/masterpage/head.php'; ?>
        <?php echo $form->getHead(); ?>
    </head>
    <body>        
        <?php include '../lib/masterpage/header.php'; ?>

        <div class="main">
            <div class="inner">
                <div class="page-header">
                    <h3><?php echo __('table_categoria');?> <small>Inserir</small></h3>
                </div>
                
                <?php echo $msg; ?>
                <?php echo $form->getForm(); ?>
            </div>
        </div>
        <?php include '../lib/masterpage/footer.php'; ?>
    </body>
</html>
```