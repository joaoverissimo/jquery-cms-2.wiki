O uso dos objetos são muito intuitivos, porem possuem estruturas variáveis de acordo com os campos da tabela.

Veja neste vídeo como usar o dataObj [Objetos](http://www.youtube.com/watch?v=345gjmbJxHM)

## New obj - Criando uma instância

O mais comum para instanciar um novo objeto:

```
$objCategoria = new objCategoria($Conexao);
$objCategoria->loadByCod(1);
```

O objeto possui a estrutura de campos da tabela:

```
echo $objCategoria->getCod();
//1
echo $objCategoria->getTitulo();
//Novidades
```

As relações do banco de dados são espelhadas em objetos associados, estes sempre com o prefixo **obj**. Portanto alguns exemplos de código:

```
echo $objNoticia->getCod();
//157
echo $objNoticia->getCategoria();
//1
echo $objNoticia->objCategoria->getTitulo();
//Novidades
```

## LoadByCod e LoadLeftByCod

Por possuir objetos associados, existem dois métodos de carregamento do objeto. O primeiro **LoadByCod** realiza um Lazy Load (Carregamento preguiçoso), ou seja, quando for acessar um objeto associado busca ao banco de dados, gera uma instância e devolve o objeto.

O segundo método **LoadLeftByCod** instância o objeto através de uma consulta left join no banco de dados. Portanto os objetos associados diretamente com a tabela irão possuir apenas uma conexão ao banco de dados.

Como principal diferença é que o primeiro método é mais rápido, desde que, você não use nenhuma das associações. Supondo que temos um pequeno portal, com as tabelas: empresa, categoria, noticia. 

* [empresa] cod, nome
* [categoria] cod, **empresa**, titulo
* [noticia] cod, **categoria**, titulo, descricao

<table><tr>
<td>$objNoticia->loadByCod</td>
<td>$objNoticia->loadLeftByCod</td>
</tr><tr><td>
```
$objNoticia->getCod();
//1 acessos ao db

$objNoticia->objCategoria->getTitulo();
//2 acessos ao db

$objNoticia->objCategoria->objEmpresa->getNome();
//3 acessos ao db
```
</td><td>
```
$objNoticia->getCod();
//1 acessos ao db

$objNoticia->objCategoria->getTitulo();
//1 acessos ao db

$objNoticia->objCategoria->objEmpresa->getNome();
//2 acessos ao db
```
</td></tr></table>

## LoadByArray e LoadLeftByArray

Na `dataClass/dbTabela.php`, existe a função [dbTabela::Listar](https://github.com/joaoverissimo/jquery-cms-2/wiki/DataClass-Estrutura-Geral#listar-e-objslist) que retorna um array ao invés de um objeto. Caso você carregado os dados através de array e deseje instanciar um objeto pode usar estas funções.

As funções internas do sistema usam muito esses métodos. Porem recomendamos que não trabalhe com arrays, a não ser que seja necessário. **Sempre prefira trabalhar com os métodos dbTabela::ObjsList ou dbTabela::ObjsListLeft**. Referencia [objslist](https://github.com/joaoverissimo/jquery-cms-2/wiki/DataClass-Estrutura-Geral#listar-e-objslist).

## Save

O método save persiste os dados ao db. Caso o obj em questão possua um cod ele irá executar update, se não, um insert.

<table><tr>
<td>Inserir</td>
<td>Editar</td>
</tr><tr><td>
```
$objCategoria = new objCategoria($Conexao);
$objCategoria->setTitulo("nova categoria");

if ($objCategoria->Save()) {
  echo $objCategoria->getCod();
  //158
}
```
</td><td>
```
$objCategoria = new objCategoria($Conexao);
$objCategoria->loadByCod(158);
$objCategoria->setTitulo("categoria atualizada");

if ($objCategoria->Save()) {
  echo "A categoria foi atualizada através de sql update";
  //A categoria foi atualizada através de sql update
}
```
</td></tr></table>

Caso ocorram erros será disparado um jquerycmsException, portanto caso deseje use um bloco try cacth:

```
$objCategoria = new objCategoria($Conexao);
$objCategoria->loadByCod(158);

try {
    $objCategoria->setTitulo("categoria atualizada");
    $objCategoria->Save();
    echo "A categoria foi atualizada através de sql update";
} catch (jquerycmsException $exc) {
    echo "Ocorreram problemas ao inserir o registro. <br /> {$exc->getMessage()}";
}
```

## Delete

O método delete irá executar um sql delete. Poderão ser realizadas deletes em objetos associados. Exemplos:

```
$objNoticia->Delete();
$objNoticia->objCategoria()->Delete();
```

## GetHtmlTemplateString e GetHtmlTemplateFile

Permite que seja usado os métodos de template ao objeto:

```
echo $objCategoria->getHtmlTemplateString("<span><b>getCod</b> - getTitulo</span>");
//<span><b>158</b> - categoria atualizada</span>
```

Veja mais sobre [Templates](https://github.com/joaoverissimo/jquery-cms-2/wiki/Templates). As templates são um recurso para pequenas e simples operações, para front end veja [Boas práticas para front end](https://github.com/joaoverissimo/jquery-cms-2/wiki/Boas-pr%C3%A1ticas-para-front-end).