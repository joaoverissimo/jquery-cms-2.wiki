No exemplo estamos a alterar a tabela **noticia**:

## 1 - Locale:

Alterar o arquivo `/locale/pt-br/noticia.csv`.

Os valores antes do ponto e virgula são as keys, não devem ser alterados. Enquanto os da direita devem receber valores corrigidos.

## 2 - Inserir

No arquivo `adm/noticia/inserir.php` alterar:

Campos do formulário; Instruções $registro->set no post.

## 3 - Editar

No arquivo `adm/noticia/editar.php` alterar:

Campos do formulário; Instruções $registro->set no post.

## 4 - Lista

No arquivo `adm/noticia/template/lista.html` alterar:

A exibição, dúvidas veja [Templates](https://github.com/joaoverissimo/jquery-cms-2/wiki/Templates)

## 5 - Deletar

Quando deletar, deve-se remover os itens associados.