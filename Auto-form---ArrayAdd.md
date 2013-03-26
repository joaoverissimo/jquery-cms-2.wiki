Quase todos os controles do autoform possuem o parâmetro $add. Este é um array com capacidades para inserir html no controle. Dessa forma poderá usar os enfeites do bootstrap, além de claro, tornar mais funcional e simples a programação com jquery.

## Adicionar um input-prepend

```
//$form->text("Seu e-mail", "email", $value, 4);
$form->text("Seu e-mail", "email", $value, 4, array('divcontrolsclass' => 'input-prepend', 'precontrol' => '<span class="add-on">@</span>'));
```

Seria renderizado:

```
<div class='control-group'>
    <label class='control-label ' for='email'>Seu e-mail: </label>
    <div class='controls '>
        <div class="input-prepend"> 
            <span class="add-on">@</span>
            <input type='text' id='email' name='email' value='' class='required email ' placeholder='Seu e-mail'   />
        </div>
    </div>
</div>
```

Veja um [Exemplo](http://twitter.github.com/bootstrap/base-css.html#prependedInput)

## Estrutura Geral

Os keys de ArrayAdd variam de acordo com o tipo de campo. Entretanto mantem-se a estrutura:
* **add**: Adiciona html dentro da tag de abertura do controle. Por exemplo se usar add para um `$form->text` estará adicionado `<input type='text' $add['add'] ...></input>`, enquanto se for um select: `<select ... $add['add'] ... > ... </select>`.
* **class**: Adiciona uma css classe ao controle. Ex.: `<input type='text' class="$add['class']" ...></input>`.
* **labelclass**: Adiciona uma classe css ao label.
* **precontrol**: Adiciona html antes do controle.
* **poscontrol**: Após o controle.
* **divcontrolsclass**: Adiciona uma classe css a div controls.
* **spanclass**: Caso possua um span adiciona a clase. Temos duas classes no bootstrap: `help-inline` e `help-block`.
* **maxlength**: Adiciona o parâmetro maxlength ao input.
* **type**: permite alterar o type do input.

## Exemplo do uso de um help-block

Os spans com texto longo não ficam bem ao lado do controle. Por isso pode-se usar a classe help-block do bootstrap:

```
$form->text("Seu e-mail", "email", $value, 4, "Este campo deve ser o seu e-mail com um arroba e dois pontos, no formato <b>nome@exempla.com.br</b>", array('spanclass' => 'help-block'));
```

Será renderizado:

```
<div class='control-group'>
    <label class='control-label ' for='email'>Seu e-mail: </label>
    <div class='controls '>
        <input type='text' id='email' name='email' value='' class='required email ' placeholder='Seu e-mail'   />
        <span class='help-block'>Este campo deve ser o seu e-mail com um arroba e dois pontos, no formato <b>nome@exempla.com.br</b></span></div>
</div>
```

## Keys válidas

### $form->start

add, class, onready.

### $form->text

add, class, labelclass, precontrol, poscontrol, divcontrolsclass, spanclass, maxlength, type

### $form->textPassword

add, class, labelclass, precontrol, poscontrol, divcontrolsclass, spanclass, maxlength

### $form->select

add, class, labelclass, precontrol, poscontrol, divcontrolsclass, spanclass

### $form->selectDb

add, class, labelclass, precontrol, poscontrol, divcontrolsclass, spanclass

### $form->checkbox

add, class, labelclass, precontrol, poscontrol, divcontrolsclass

### $form->textarea

add, class, labelclass, precontrol, poscontrol, divcontrolsclass, spanclass, maxlength, type

### $form->file

add, class, labelclass, precontrol, poscontrol, divcontrolsclass, spanclass, maxlength, type

### $form->fileImagems

add, class, labelclass, precontrol, poscontrol, divcontrolsclass, spanclass, maxlength, type

### $form->telefone

add, class, labelclass, precontrol, poscontrol, divcontrolsclass, spanclass, maxlength, type

### $form->data

add, class, labelclass, precontrol, poscontrol, divcontrolsclass, spanclass, maxlength, type

### $form->datatime

add, class, labelclass, precontrol, poscontrol, divcontrolsclass, spanclass, maxlength, type

### $form->calendario

add, class, labelclass, precontrol, poscontrol, divcontrolsclass, spanclass, maxlength, type

### $form->capchaField

add, class, labelclass, precontrol, poscontrol, divcontrolsclass, spanclass, maxlength, type

### $form->fckEditor

add, class, labelclass, precontrol, poscontrol, divcontrolsclass, spanclass, maxlength, type

### $form->send

add, btn1class, btn2class, btn1value, btn2add, btn1icon, btn2icon

### $form->send_cancel

add, btn1class, btn2class, btn1value, btn2add, btn1icon, btn2icon
