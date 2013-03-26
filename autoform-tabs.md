O boostrap possui um recurso muito útil para abas. Aqui um exemplo simples de como usar o autoform tabs:

```

$form_tabs = new autoform2tabs();
$form_tabs->addTab("Principal");
$form_tabs->addTab("Imagens");

//FORM
$form = new autoform2();
$form->start("cadastro", "", "POST");
$form->insertHtml($form_tabs->start());
$form->insertHtml("aba 01");
$form->insertHtml($form_tabs->tab());

$form->insertHtml("Aba 02");
$form->insertHtml($form_tabs->end());

$form->send_cancel("Salvar", $cancelLink);
$form->end();

```