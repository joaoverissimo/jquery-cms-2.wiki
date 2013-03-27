A seguir a lista das funções, o exemplo é a tabela Categoria, com código e titulo.

# Carregar

Carrega um array com o código desejado:

```
//dbCategoria::Carregar($Conexao, $cod);
dbCategoria::Carregar($Conexao, 1);
```

Opcionalmente pode-se acessar através de outro campo:

```
//dbCategoria::Carregar($Conexao, $valor, $campo);
dbCategoria::Carregar($Conexao, "Notícias", "titulo");
```

Em ambos o exemplo o retorna será o seguinte array:

```
Array
(
    [cod] => 1
    [titulo] => Notícias
)
```

# CarregarLeft

Carrega um array executando um leftjoin nas tabelas associadas. No caso da tabela Categoria o retorno seria o mesmo do método Carregar devido não possuir associações. 

Entretanto em um exemplo da tabela Noticia que possui cod, titulo, categoria e descricao:

```
//dbNoticia::CarregarLeft($Conexao, $cod);
dbNoticia::CarregarLeft($Conexao, 1);
```

O retorno seria:

```
Array
(
    [cod] => 1
    [categoria] => 1
    [titulo] => clip board
    [descricao] => Lorem ipsum dolor sit amet, consectetuer adipiscing elit ...
    [categoria_cod] => 1
    [categoria_titulo] => Notícias
)
```

Observe que por possuir uma associação com a tabela categoria, ela é retornada no formato da key tabela_campo. Por exemplo **categoria_titulo**.

# getMax

Retorna o sql MAX em relação a primarykey da tabela. Por exemplo:

```
//dbCategoria::getMax($Conexao);
//dbCategoria::getMax($Conexao, $increment1);
dbCategoria::getMax($Conexao);
```

Retornará o maior cod, opcionalmente a bool $increment1 pode somar um ao getMax - por padrão é false. 

Nós usamos isso no jqueryImage, ao salvar uma nova imagem, é adicionado o prefixo do código ao nome do arquivo, então: se a última imagem possui código 100, iremos salvar o nome da imagem a ser inserida **101**_nomeimagem.jpg. Nesse caso usamos `dbJqueryImage::getMax($Conexao, true)` para retornar o **101**.

# Inserir

A função que permite inserir diretamente ao banco de dados.

```
//dbTabela::Inserir($Conexao, $campos....);
dbCategoria::Inserir($Conexao, $titulo);
```

Não recomendamos o uso direto, prefira fazer inserções através de objetos. Ela tem bastante utilidade para que seja sobrescrita. [DataClass Alterações e sobrescrições](https://github.com/joaoverissimo/jquery-cms-2/wiki/DataClass-Altera%C3%A7%C3%B5es-e-sobrescri%C3%A7%C3%B5es)