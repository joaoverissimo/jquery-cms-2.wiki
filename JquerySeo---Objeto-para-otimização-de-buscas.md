# Visão Geral
Este tutorial irá demonstrar como integrar o objeto seo a uma tabela de notícias. Para tornar o exemplo mais claro notícias terá apenas título.

## A página de inserção
Para facilitar a visualização do código, as linhas que são inseridas por padrão serão comentadas (não comente em seu código).

A única explicação importante é o campo $ctrlSeo->keyTitle. Esta propriedade é opcional, e irá adicionar uma palavra chave com o título desejado. Isso melhora muito a pesquisa no sistema.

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

## A página de edição
```
<?php
//[...]
//$registro->loadByCod($_GET["cod"]);

$ctrlSeo = new CtrlJquerySeo($Conexao, $registro->getSeo());

//POST
//[...]

    //try {
        $registro->setSeo($ctrlSeo->updateByPost());
        //$exec = $registro->Save();
        //[...]

    }
}

//FORM
//$form = new autoform2();
//[...]
$form->insertHtml($ctrlSeo->getCtrl());
//[...]
        <?php //include '../lib/masterpage/head.php'; ?>
        <?php //echo $form->getHead(); ?>
        <?php echo $ctrlSeo->getHead(); ?>
//[...]
```

## Adicionando a tabela para pesquisa
Em `adm/jqueryseotabela/index.php` é possível adicionar uma tabela para pesquisa. Ao inserir, será criado o arquivo: `\jquerycms\seobusca\inc-TABELA.php`. Ele será incluído através de um include na busca.

A busca será realizada pelo arquivo `\seobusca.php`, que recebe o parâmetro **palavra** para buscar a palavra com like, ou url, para buscar a url da palavra-chave.

Para buscas com url, é possível ativar o mod_rewrite: `RewriteRule ^busca/([a-z0-9-]+)/?$ /seobusca.php?url=$1 [NC]`, após esta configuração, acessar o arquivo `\jquerycms\dataObj\objJqueryseopalavra.php` e marcar alterar para true o resultado da função **ativarRewriteEngine**.

Observe que para funcionar, o obj notícia deve possuir descomentado o método **getRewriteUrl**.

## A página de detalhes
O objJquerySeo possuí dois métodos importantes para o detalhe da página:

### getHeadTags
A ser usado no head, renderizará as tags e metas: title, meta name='keywords', meta name='description' e link rel='canonical'.

Use: 
```
<!DOCTYPE HTML>
<html>
    <head>
    <?php echo $objNoticia->objSeo()->getHeadTags("titulo caso jqueryseo.titulo seja em branco", $objNoticia->getRewriteUrl(true)); ?>
```

### getKeysCloud
Obtém a nuvem de tags. Observe que sera adicionado a classe size1 a size7 de acordo com a frequência (count) da palavra chave.
Use:
```
<?php echo $obj->objSeo()->getKeysCloud(true); ?>
<style>
.seo_cloud li {display: inline-block; margin-right: 10px;}
.seo_cloud li .size1 {font-size: 10px;}
.seo_cloud li .size2 {font-size: 12px;}
.seo_cloud li .size3 {font-size: 14px;}
.seo_cloud li .size4 {font-size: 16px;}
.seo_cloud li .size5 {font-size: 18px;}
.seo_cloud li .size6 {font-size: 20px;}
.seo_cloud li .size7 {font-size: 22px;}
</style>
```

## Ao deletar
O arquivo `\jquerycms\dataClass\dbNoticia.php`, na função **Deletar**, deve possuir estrutura semelhante a:
```
$obj = new objNoticia($Conexao);
$obj->loadByCod($cod);

$exec = parent::Deletar($Conexao, $cod);

$obj->objSeo()->Delete();


return $exec;
```

## Obtem o controle de busca
```
<?php echo CtrlJquerySeoBusca::getCtrl('busca', ''); ?>
```