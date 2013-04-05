No exemplo estamos a alterar a tabela **noticia**:

## 1 - Locale:

Alterar o arquivo `/locale/pt-br/noticia.csv`.

Os valores antes do ponto e virgula são as keys, não devem ser alterados. Enquanto os da direita devem receber valores corrigidos. [Suporte multi idiomas](https://github.com/joaoverissimo/jquery-cms-2/wiki/Suporte-Multi-Idiomas)

## 2 - Inserir

No arquivo `adm/noticia/inserir.php` alterar:

Campos do formulário; Instruções $registro->set no post. [Admin Inserir](https://github.com/joaoverissimo/jquery-cms-2/wiki/Admin-Inserir-Estrutura-Geral)

## 3 - Editar

No arquivo `adm/noticia/editar.php` alterar:

Campos do formulário; Instruções $registro->set no post. [Admin Editar](https://github.com/joaoverissimo/jquery-cms-2/wiki/Admin-Editar-Estrutura-Geral)

## 4 - Lista

No arquivo `adm/noticia/template/lista.html` alterar:

A exibição da tabela que exibe os dados, dúvidas veja [Templates](https://github.com/joaoverissimo/jquery-cms-2/wiki/Templates) e [Admin Index](https://github.com/joaoverissimo/jquery-cms-2/wiki/Admin-Index-Estrutura-Geral)

## 5 - Deletar

Quando deletar, deve-se remover os itens associados. [Admin Deletar](https://github.com/joaoverissimo/jquery-cms-2/wiki/Admin-Deletar-Estrutura-Geral)