DataFilter é o recurso de filtro, tentamos projeta-lo para ser seguro e evitar injeções de sql. Pedimos que se tenha alguma questão ou problema, em especial de segurança, que nos envie um issues para podemos tratar-lo o mais breve possível.

## A estrutura básica para declarar um filtro será:

```
$where = new dataFilter("tabela.campo", "valor");
$where->add("tabela.campo2", "valor2");
```

O campo deve obrigatoriamente ser precedido de sua tabela e de um ponto. Para facilitar as dicas de código do netbeans, na classe dbTabela possuem os campos como constantes, dessa forma, como exemplo a tabela Categoria que possui apenas cod (int primary auto-increment) e titulo (var char 255):

`dbCategoria::_cod` é igual a: **"categoria.cod"**; e, <br />
`dbCategoria::_titulo` é igual a: **"categoria.titulo"**

Ou seja, pode ser usado assim:

```
$where = new dataFilter(dbCategoria::_cod, 2);
```

Que retornará as categorias com código igual dois. Renderizado em SQL como `WHERE categoria.cod = 2` Ou:

```
$where = new dataFilter(dbCategoria::_cod, "0", dataFilter::op_majore);
$where->add(dbCategoria::_titulo, "teste", dataFilter::op_likeMatches);
```

Retornará as categorias com código maior que zero e que os titulos like "teste". Em SQL: `WHERE categoria.cod > 0 AND titulo LIKE '%teste%'`.

## Inspeção ao código - SqlSimple

O objeto dataFilter executa a query através de PDO, para aumentar a segurança é criado parâmetros. Isso torna as coisas um pouco mais difíceis quando algo está dando errado e não recebemos os registros esperados pela consulta.

Para facilitar o processo de inspeção, o dataFilter possui a função `SqlSimple`. Que serve para que seja impresso na tela o sql where diretamente com valor ao invés de parâmetros.

```
$where = new dataFilter(dbCategoria::_cod, "0", dataFilter::op_majore);
$where->add(dbCategoria::_titulo, "teste", dataFilter::op_likeMatches);

echo $where->SqlSimple();
```

Irá imprimir na tela:

```
categoria.cod > '0' AND categoria.titulo LIKE '%teste%'
```

Dessa forma você poderá executar o código diretamente no phpmyadmin.

## ValidFields

Se um dataFilter passar por uma classe dbTable (como por exemplo dbCategoria) irá ser definidos somente os campos válidos para a tabela atual. Então caso receba a mensagem:

> 'Problema para listar sql. Coluna ... desconhecida. Campos válidos: 

Use um dos campos válidos ou mesmo dbTABELA_CAMPO. Ex.: `dbCategoria::_cod`.

## Operações permitidas

* op_equals: igual `=`
* op_majorequals: maior igual `>=`;
* op_minorquals: menor igual `<=`;
* op_majore: maior `>`;
* op_minor: menor `<`;
* op_different: diferente `!=`;
* op_like: like `LIKE`;
* op_likeMatches: like com match `LIKE %...%`;
* op_incommavalues: em um dos valores separados enviados por virgula `field in (1,2,3)`;
* op_notincommavalues: não está em um dois valores separados por virgula `field not in (1,2,3)`;
* op_inarrayvalues: envie os valores em um array;
* op_notinarrayvalues: envie os valores não desados em um array;
* op_between: entre (envie 10,40) `between 10 and 40`;
* op_notbetween: veja op_between `not between 10 and 40`;
* op_isnull: campo seja nulo `isnull`;
* op_notnull: campo não seja nulo `notnull`;
* op_injectsql: injeta sql diretamente `injectsql`;

## op_injectsql

Injeta sql diretamente na query. Permite fazer consultas complexas como:

```
$where->add(dbCategoria::_cod, "in (select cod from bairros WHERE bairro = 5)", dataFilter::op_injectsql);
```