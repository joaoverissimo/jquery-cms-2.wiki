# Visão Geral
Este tutorial irá demonstrar como integrar o objeto seo a uma tabela de notícias. Para tornar o exemplo mais claro notícias terá apenas título.

## A página de inserção
Para facilitar a visualização do código, as linhas que são inseridas por padrão serão comentadas (não comente em seu código).

```
<?php
//[...]

//$registro = new objNoticia($Conexao);
$ctrlSeo = new CtrlJquerySeo($Conexao);

//POST
if (count($_POST) > 0) {
    //[...]
    try {
        $ctrlSeo->keyTitle = issetpost('titulo');
        $registro->setSeo($ctrlSeo->inserirByPost());
        //$exec = $registro->Save();

        //[...]

//FORM
//$form = new autoform2();
//[...]

$form->insertHtml($ctrlSeo->getCtrl());

//[...]

        <?php //include '../lib/masterpage/head.php'; ?>
        <?php //echo $form->getHead(); ?>
        <?php echo $ctrlSeo->getHead(); ?>
    [...]
```