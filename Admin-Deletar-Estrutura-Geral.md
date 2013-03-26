Manteremos o exemplo da tabela Categoria que possui apenas cod (int primary auto-increment) e titulo (var char 255).

De forma semelhante a [Editar](https://github.com/joaoverissimo/jquery-cms-2/wiki/Admin-Editar-Estrutura-Geral), a página `deletar.php` valida a querystring cod, cria um obj chamado registro e carrega pelo código.

```
$deletar = issetpost('delete');
```

Valida no post se o formulário foi submetido através do botão delete.

```
$exec = $registro->Delete();
```

Deleta o registro.

```
$form->insertHtml("<p>Esta ação irá deletar o registro #{$registro->getCod()}. Você tem certeza que deseja fazer isso?</p>");
// ... deletar o registro #{$registro->getCod()} - {$registro->getTitulo()}. Você tem certeza ...
```

Exibe uma mensagem sobre que esta ação irá deletar o registro. Observe no comentário que poderia facilmente ser adicionado o titulo do registro que está prestes a ser excluído.