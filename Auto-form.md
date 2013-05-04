# Autoform 2
O autoform2 é o sistema de formulários do Jquery cms, ele controla via servidor os formulários.

Um vídeo demonstrando os seus recursos: [vídeo auto-form2](http://www.youtube.com/watch?v=RlbVLpiEz_0)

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
*Veja no item [Lista de validações](https://github.com/joaoverissimo/jquery-cms-2/wiki/Auto-form---Controles-de-formul%C3%A1rio#lista-de-validaes) as validações permitidas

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
$add um array que permite "inserir" html na estrutura padrão dos controles [Veja mais sobre a array add](https://github.com/joaoverissimo/jquery-cms-2/wiki/Auto-form---ArrayAdd).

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

### Checkbox
Cria um input checkbox:
```
$form->checkbox("Label", 'name_input', $valor, 0);
```

Veja como receber o post de um checkbox através de [IssetPostInteger](https://github.com/joaoverissimo/jquery-cms-2/wiki/Fun%C3%A7%C3%B5es---IssetPost-e-IssetPostInteger#issetpostinteger)

### Textarea
Cria um textarea:
```
$form->textarea("Label", 'name_input', $valor, 0);
```

### Hidden
Cria um input hidden:
```
$form->hidden("name_input", $valor);
```
Não possui label, validação e span.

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
`"1,2,3"` São os values das options <br />
`"Sim, Não, Talvez"` O texto das options

Exemplo:
```
<select id='name_input' name='name_input' class=' '  >
  <option value='1'>Sim</option>
  <option value='2'>Não</option>
  <option value='3'>Talvez</option>
</select>
```

### selectDb
Este controle cria um select buscando no banco de dados, para isso, é necessário escolher a tabela, o campo 1 e campo 2:
```
//$form->selectDb($label, $name, $value, $validate, $Conexao, $tabela, $campo1Val, $campo2Txt, $where, $orderBy);
$form->selectDb("Label", 'name_input', $valor, 0, $Conexao, "categoria", "cod", "titulo");
```

Opcionalmente pode-se enviar um dataFilter e um DataOrder:
```
$where = new dataFilter(dbCategoria::_cod, 3, dataFilter::op_minorquals);
$orderBy = new dataOrder(dbCategoria::_titulo, "ASC");
$form->selectDb("Label", 'name_input', $valor, 0, $Conexao, "categoria", "cod", "titulo", $where, $orderBy);
```

O exemplo acima retorna um select com filtradas pelo **cod maior igual 3** e **ordenadas pelo titulo**. Leia sobre [DataFilter](https://github.com/joaoverissimo/jquery-cms-2/wiki/DataFilter) e [DataOrder](https://github.com/joaoverissimo/jquery-cms-2/wiki/DataOrder).

### File
Cria um input do tipo file:
```
$form->file("Label", 'name_input', null, 1);
```

Em especial o file possui valor null e normalmente são requeridos.

### FileImagems
Cria um input para o envio de uma jqueryimage.
```
https://github.com/joaoverissimo/jquery-cms-2/wiki/Jquery-Image
```
Saiba mais sobre a [Jquery Image](https://github.com/joaoverissimo/jquery-cms-2/wiki/Jquery-Image).

### Telefone
Cria um controle para telefone. Formato DDD + NUM. Não foi adicionada muitas validações para permitir flexibilidade do controle.
```
$form->telefone("Label", 'name_input', "48-12340000", 0);
```

### Data
Cria um controle com mascara para data:
```
$form->data("Label", 'name_input', $valor, 10);
```
Detalhe que a validação é 10, ou seja, data requerida.

### Datatime
```
$form->datatime("Label", 'name_input', $valor, 12);
```
Detalhe que a validação é 12, ou seja, datatime requerido.

### Calendario
Cria um input com um pequeno calendario.
```
$form->calendario("Label", 'name_input', $valor, 10);
```

### Capcha
Veja em [Auto form Capcha](https://github.com/joaoverissimo/jquery-cms-2/wiki/Auto-form-Capcha).

### fckEditor
Cria um editor do estilo ckEditor.
```
$form->fckEditor("Label", 'name_input', $valor, 1);
```

## Funções úteis

### send
Cria um botão submit, opcionalmente um botão reset:
```
$form->send("Salvar");
```

### send_cancel
Cria um botão submit, opcionalmente um link ao cancelar:
```
$form->send_cancel("Salvar", "index.php", "", "Retornar para index");
```

### insertHtml
Insere html ao formulário
```
$form->insertHtml("<p>Preencha o formulário abaixo</p>");
//$form->text("Label", 'name_input', $valor, 0);
```

### LabelControlGroup
Cria um ControlGroup - div especial para formulários no bootstrap:
```
LabelControlGroup($label, $htmlInnerCtrl);
```

Exemplo de uso:
```
$form->insertHtml(autoform2::LabelControlGroup("Tipo de usuário", "Administrador <i style='font-size: x-small'>* somente leitura</i>"));
//$form->text("Label", 'name_input', $valor, 0);
```

Renderizará:
```
<div class='control-group'>
  <label class='control-label '>Tipo de usuário: </label>
  <div class='controls '>
      Administrador 
      <i style='font-size: x-small'>* somente leitura</i>
  </div>
</div>
```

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