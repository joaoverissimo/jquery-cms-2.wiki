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

Inserir retorna o código do último registo inserido, ou false, caso não seja possível salvar.

Não recomendamos o uso direto, prefira fazer inserções através de objetos. Ela tem bastante utilidade para que seja sobrescrita. [DataClass Alterações e sobrescrições](https://github.com/joaoverissimo/jquery-cms-2/wiki/DataClass-Altera%C3%A7%C3%B5es-e-sobrescri%C3%A7%C3%B5es)

A explicação para preferir inserir e editar usando objetos é a re-criação de código. Inserir/editar pela classe db ou pelo obj é um processo muito semelhante, porem ao adicionar um campo, por exemplo, adicionar o campo titulo_url para a tabela Categoria. Se usado a classe dbCategoria implicaria em alterar todos os pontos que o registro é editado ou alterado. Em contrapartida com objetos não.

Um exemplo mais claro seria o campo visitas em uma tabela qualquer. Ao acessar alguma página esse campo é editado para visitas + 1. Se fosse pela classe db deveriam ser alteradas das as updates relacionadas a essa manipulação simples, porem, com objetos não é necessário essa alteração.

# Update

```
//dbTabela::Update($Conexao, $cod, $campos....);
dbCategoria::Update($Conexao, $cod, $titulo);
```

Faz uma operação de editar o registro. Da mesma forma que em insert, é indicado que seja sobrescrita e não usada diretamente.

# Deletar

```
dbCategoria::Deletar($Conexao, $cod);
```

Deleta o registro enviado por código.

# DeletarWhere

```
$where_noticia = new dataFilter(dbNoticia::_categoria, $cod);
dbNoticia::DeletarWhere($Conexao, $where);
```

Deleta sore uma determinada condição de uma dataFilter. Leia mais sobre um [DataFilter](https://github.com/joaoverissimo/jquery-cms-2/wiki/DataFilter).

# Listar e ObjsList

A função Listar retorna uma array de array de registros, enquanto o ObjsList retorna um array de objetos. É preferível usar o ObjsList.

<table><tr><td>
```
dbCategoria::Listar($Conexao)
```
</td><td>
```
dbCategoria::ObjsList($Conexao)
```
</td></tr><td>
```
Array
(
    [0] => Array
        (
            [cod] => 2
            [titulo] => Novidades
        )

    [1] => Array
        (
            [cod] => 1
            [titulo] => Notícias
        )

)
```
</td><td>
```
Array
(
    [0] => objCategoria Object
        (
            [Conexao:protected] => PDO Object
                (
                )

            [die:protected] => 1
            [cod:protected] => 2
            [titulo:protected] => Novidades
        )

    [1] => objCategoria Object
        (
            [Conexao:protected] => PDO Object
                (
                )

            [die:protected] => 1
            [cod:protected] => 1
            [titulo:protected] => Notícias
        )

)
```
</td></tr></table>

Como vantagem para usar o ObjsList é que será possível acessar aos objetos associados. Veja mais em [DataObj](https://github.com/joaoverissimo/jquery-cms-2/wiki/DataObj-Estrutura-Geral).

# ListarLeft e ObjsListLeft

Estes métodos executam o select usando leftjoin com todas as tabelas relacionadas por foreign key, por isso retornam arrays ou objetos completos. Veja em [LoadByCod e LoadLeftByCod](https://github.com/joaoverissimo/jquery-cms-2/wiki/DataObj-Estrutura-Geral#loadbycod-e-loadleftbycod).

## Parâmetros opcionais 

Observe que os parâmetros são os mesmos:

```
dbCategoria::Listar($Conexao, $where = "", $orderBy = "", $limit = "");
dbCategoria::ObjsListLeft($Conexao, $where = "", $orderBy = "", $limit = "");
```

O $where pode ser uma string SQL semelhante `cod = 1`, porem preferencialmente deve ser um [dataFilter](https://github.com/joaoverissimo/jquery-cms-2/wiki/DataFilter).

O $orderBy também pode ser SQL `cod desc`, entretanto se os dados vem de um get ou post prefira usar um [DataOrder](https://github.com/joaoverissimo/jquery-cms-2/wiki/DataOrder).

O último, $limit é o valor para SQL limit, envie `0,10`, `0,1`, `10,10`, etc. Somente houver a necessidade de paginação então veja [dataPager](https://github.com/joaoverissimo/jquery-cms-2/wiki/dataPager).

# template

Imprime uma template com base base em uma $ObjsList. Veja mais em [Templates](https://github.com/joaoverissimo/jquery-cms-2/wiki/Templates).

# CorrigeValoresSimples e CorrigeValoresSimplesAll

São funções reservadas a classe que corrigem valores de datas e datatimes.