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

```
$this->retornarAddArray($add, "add, class, labelclass, precontrol, poscontrol, divcontrolsclass, spanclass");
```