Os templates estarão localizados na pasta `adm/TABELA/templates`. Por padrão o jquerycms irá criar dois templates o `lista.html` é usado na página index.php da tabela para gerar a lista de registros da index. Enquanto o `__reference.html` servirá de referência para novas templates.

A ideia por traz das templates é separar o código html do código php. Embora isso sirva penas para coisas de baixa complexabilidade.

## __reference

Portanto caso deseje uma nova template comece assim:

```
<?php

require_once 'jquerycms/config.php';

$dados = dbCategoria::ObjsList($Conexao);
echo dbCategoria::template($dados, "__reference.html");
```

Isso irá imprimir algo como:

```
<table>
    <tr>
        <th>Cod</th>
        <th>Titulo</th>
    </tr>
    
        <tr>
            <td>2</td>
            <td>Novidades</td>
        </tr>
    
        <tr>
            <td>1</td>
            <td>Notícias</td>
        </tr>
    
</table>
// [..] neste caso não possui associações 
```

## Minha Template

Então se você abrir a `__reference.html`, salvar como `minhatemplate1.html` e editar o código deste novo arquivo para:

```
<repeat>
    getCod - getTitulo <hr />
</repeat>
```

A saída de código para a instrução `echo dbCategoria::template($dados, "minhatemplate1.html");` será:

```
    2 - Novidades <hr />
    1 - Notícias <hr />
```

## Objetos Associados

De forma semelhante aos objetos, é prestado suporte a associações entre objetos. Por isso, supondo que categoria possuísse um campo imagem, que fosse associado a tabela jqueryImage, isso seria funcional:

```
<repeat>
    getCod - getTitulo - objImagem->getSrc(100, 70, 1)<hr />
</repeat>
```

Informe parenteses somente para funções que possuam parâmetros. Por exemplo, para obter o código da imagem: `objImagem->getImagem`, não é necessário `()` ao final, pois não possui parâmetros.

## Considerações importantes

O recurso de template foi projetado para o admin, no front-end espera-se que se use as [Boas práticas para front end](https://github.com/joaoverissimo/jquery-cms-2/wiki/Boas-pr%C3%A1ticas-para-front-end). Portanto não tem-se por objetivo substituir o uso de consagrados sistemas de templates no php.