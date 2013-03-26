Para trabalhar com capcha o autoform possui um recurso próprio de capchas.

```
$msg = "";
```

Cria-se uma mensagem com o valor vazio. Ela irá receber a mensagem de erro caso as letras não coincidam.

```
//$form = new autoform2();
//$form->start("cadastro", "", "POST");

//$form->text("Seu e-mail", "email", $value, 4);
$form->capchaField();
//[..]
```

Adiciona o capcha ao formulário.

```
<?php echo $msg; ?>
```

Imprime a mensagem na tela.

```
//POST
if (count($_POST) > 0) {
    if (autoform2::capchaValidate()) {
        //Salve ou faça sua ação aqui...
    } else {
        $msg = fEnd_MsgString("Letras de segurança inválidas.", "error");
    }
}
```

Faz a validação do capcha, se retornar verdadeiro execute o seu código, caso falso, envia uma mensagem informando que as letras são diferentes.

## Um exemplo completo

```
<?php
require_once 'jquerycms/config.php';

$msg = "";
$value = "";

//POST
if (count($_POST) > 0) {
    if (autoform2::capchaValidate()) {
        $value = $_POST["email"];

        //Salve ou faça sua ação aqui...
        
        $msg = fEnd_MsgString("O registro foi salvo com sucesso.", "success");
    } else {
        $msg = fEnd_MsgString("Letras de segurança inválidas.", "error");
    }
}

$form = new autoform2();
$form->start("cadastro", "", "POST");

$form->text("Seu e-mail", "email", $value, 4);
$form->capchaField();

$form->send("Enviar");
$form->end();
?><!DOCTYPE HTML>
<html>
    <head>
        <link href="/jquerycms/js/bootstrap/css/bootstrap.min.css" rel="stylesheet" media="screen">
        <script type='text/javascript' src='/jquerycms/js/jquery-1.6.2.min.js'></script>
        <script src="/jquerycms/js/bootstrap/js/bootstrap.min.js"></script>

        <?php echo $form->getHead(); ?>

    </head>
    <body>  

        <?php echo $msg; ?>
        <?php echo $form->getForm(); ?>
    </body>
</html>
```