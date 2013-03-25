# Autoform 2
O autoform2 é o sistema de formulários do Jquery cms, ele controla via servidor os formulários.

## Um formulário simples:

```
<?php
//REQUIRE e VALIDA PÁGINA
require_once 'jquerycms/config.php';

$valor = "meu campo";

//FORM
$form = new autoform2();
$form->start("cadastro", "", "POST");

$form->text("Preencha ao lado", 'valor', $valor, 1);

$form->send_cancel("Salvar");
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

        <?php echo $form->getForm(); ?>

    </body>
</html>
```

`$form = new autoform2();` Cria uma nova instância da classe autoform2.

`$form->start("cadastro", "", "POST");` Inicia um formulário com o name cadastro, com a action em branco e método POST. <br />*O sistema irá identificar que a ação está em branco e preencherá com a url da página atual.

`$form->text("Preencha ao lado", 'valor', $valor, 1);` Adiciona um controle de type text, com o label Preencha ao lado, name valor, value da variável $valor, e 1 significa que é requerido. <br />
*Veja no item [Lista de validações](#lista-de-validaes) as validações permitidas

`$form->send_cancel("Salvar");` Adiciona um button do tipo submit com o texto Salvar.

`$form->end();` Fecha o formulário.

`<?php echo $form->getHead(); ?>` Obtêm o cabeçalho do formulário, serão gerados vários javascripts de acordo com os controles e requisições de validação.

`<?php echo $form->getForm(); ?>` Obtêm o formulário.

## Lista de Validações
Validação fica sendo entendido pelo parâmetro $validate, com excessão de alguns poucos controles como o hidden todos possuem este parâmetro. O valor padrão deste campo é 0 (zero), ou seja, não será requerido nem validado.

* **0**: Não requerido
* **1**: Requerido
* **2**: Número Requerido
* **3**: Número
* **4**: E-mail Requerido
* **5**: E-mail
* **6**: Url Requerido
* **7**: Url
* **8**: Somente Dígitos
* **9**: Data no formato br (31/12/2013)
* **10**: Data no formato br Requerida
* **11**: Tempo no formato hh:mm:ss
* **12**: Tempo no formato hh:mm:ss Requerido

## Parâmetros opcionais
Ao desenvolver tentou-se usar o seguinte padrão para a ordem dos parâmetros:
`function text($label, $name, $value = '', $validate = '0', [..], $span = '', $add = '')`

Onde: 
$label e $name são obrigatórios;
$value e $validate são opcionais e repsectivamente representam o value e o tipo de validação;
Alguns outros parametros podem ser adicionados de acordo com o controle (como por exemplo o selectDb);
$span retorna um span, pode ser usado como uma dica, ou explicação sobre o campo;
$add um array que permite "inserir" html na estrutura padrão dos controles.

## Controles Básicos

### Text
Insere um input de type text
```
$form->text("Label", 'name_input', $valor, 0);
```

### textPassword
Input com type password
```
$form->textPassword("Label", 'name_input', $valor, 0);
```

### Url
Campo com máscara de url (incluirá automaticamente o http:// afim de facilitar a validação)
```
$form->url("Label", 'name_input', $valor, 0);
```

### floatInteger
Campo que será formtado como real brasil, porem enviado ao post como integer.
```
$form->floatInteger("Label", 'name_input', $valor, 0);
```

### Select
Cria um controle select com options/values passados através de uma string separada por virgulas:
```
$form->select("Label", 'name_input', $valor, 0, "1,2,3", "Sim, Não, Talvez");
```
`"1,2,3"` São os values das options
`"Sim, Não, Talvez"` O texto das options

## Estilização

### Fieldset
Para abrir e fechar um fieldset:
```
$form->start("cadastro", "", "POST");

$form->fieldset("Minha legenda");
$form->text("Preencha ao lado", 'valor', $valor, 1);
$form->fieldsetOut();

$form->send_cancel("Salvar");
```