Eu que lhes escrevo sou João Verissimo, programador apaixonado e extremamente contrário ao uso de editores WYSIWYG para desenvolvimento. Porem como eu lhe disse sou programador, uma boa equipe não é composta somente de programadores, por isso, trabalhamos muito até alcançar uma estrutura de separações de arquivos que satisfizesse a designers também.

Não que possamos satisfazer a todos, porem nossas boas práticas tem como foco a intuitividade dos includes e suporte a dreamweaver. 

# Blocos php no inicio do arquivo

Isso é produtivo para programadores e indiferente para editores WYSIWYG.

# Estrutura geral do html

Toda página deve possuir a estrutura básica de html. Isso facilita muito a identação do código **(em especial no netbeans no menu Código Fonte > Formatar [Shift + Alt + F])**. 

# A tag head

Alguns arquivos de js e css são usados somente em uma página especifica, porem outros são comuns a todas as páginas. Além disso, elas precisam de tags especiais, como title. Por isso a tag head possui um include ao include head.php mas permite alterações individuais.

```
<html>
<head>
    <?php include 'masterPage/head.php'; ?>

    <title><?php echo $pageTitle; ?></title>
```

# A tag body

A tag body pode possuir classes de css:

```
<body class="interna contato">
```

# tags php

Sempre prefira usar nos seguintes exemplos:

```
<title><?php echo $pageTitle; ?></title>


<a href="<?php echo $objCategoria->getRewriteUrl(); ?>">
  <span><?php echo $objCategoria->getTitulo(); ?></span>
</a>

<?php if ($dados) : ?>
  <ul>
    <?php foreach($dados as $obj) : ?>
      <li><?php echo $objCategoria->getTitulo(); ?></li>
    <?php endforeach; ?>
  </ul>
<?php endif; ?>

```

Isso facilita bastante a leitura do código, sem contar que permite a auto identação do código **Shift + Alt + F** no netbeans.