Normalmente a engenharia de software recomenda que relacionamentos bi-direcionais sejam realizados através de uma tabela de associação. Entretanto por questões de otimização (e, no jquerycms para poder usar leftjoins integrados) são usadas relações bi-direcionais conforme representado na figura abaixo:

![imobiliaria-usuario](https://sites.google.com/site/jquerycms/home/objetos-bi-direcionais.png)

Esta representação significa que temos uma tabela chamada imobiliaria que possui um usuário e outra tabela chamada usuario que possui uma imobiliaria.

# Inserir objetos bi-direcionais
O código abaixo: 1) insere no banco de dados uma imobiliária com o valor de usuário nulo; 2) insere um usuario com o cod da imobiliaria inserida; 3) associa o cod do usuario recem inserido a imobiliaria e salva o registro imobiliaria.
```
require_once 'jquerycms/config.php';

$objImob = new objImobiliaria($Conexao);
$objImob->setTitulo("Imobiliaria Casa Nova");
$objImob->setUsuario(false); //Insere usuario com valor nulo *necessario permitir nulo no db

try {
    $objImob->Save();
} catch (Exception $exc) {
    echo $exc->getMessage();
    exit();
}

$objUsuario = new objUsuario($Conexao);
$objUsuario->setNome("João Da Luz");
$objUsuario->setImobiliaria($objImob->getCod());

try {
    $objUsuario->Save();

    $objImob->setUsuario($objUsuario->getCod());
    $objImob->Save();
} catch (Exception $exc) {
    echo $exc->getMessage();
}
```

# Excluindo objetos bi-direcionais
O código abaixo: 1) Carrega o objeto imobiliária; 2) Carrega para a memória o objeto usuário; 3) define e salva o valor de usuário da imobiliária nulo (observe que o objeto usuário continua carregado na memória); 4) Exclui o usuario; 5) Exclui a imobiliária;
```
require_once 'jquerycms/config.php';

$objImob = new objImobiliaria($Conexao);
$objImob->loadByCod(10);

$objImob->objUsuario(); //Carrega o objeto para memoria
$objImob->setUsuario(false); //Define como nulo
try {
    $objImob->Save(); //Update imobiliaria com usuario nulo
    $objImob->objUsuario()->Delete(); //Deleta o usuario
    $objImob->Delete(); //Deleta a imobiliaria
} catch (Exception $exc) {
    echo $exc->getMessage();
}
```