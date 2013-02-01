O Jquery Image é o recurso de imagens do sistema Jquery Cms. Será necessário adicionar um relacionamento no banco de dados.
![Relacionamento](https://da04e8f1-a-62cb3a1a-s-sites.googlegroups.com/site/jquerycms/home/jquery-image.png?attachauth=ANoY7co9vGhjZvEB4eIYALAhfx0IwDW49gMkMqV2VN44ygQKrVhBqujmCZEuUPB4ecJEd0YBT7PHTVbqrVFw7Gd9B8BxVSJM6Ga7gZTsY-e9WoJQv1J2AMUDB9DFE4WfAE-hDuVVggf_nTT1J_pq84k0T2QFI8v-mqauy5oMsCgZO1tw9h1KOoxYhWvENN9H-5eWq0QiWKhEbc1GFVm1OlUtNaY0WWO8Qg%3D%3D&attredirects=0)

# Alterando o admin

## Inserir
Arquivo adm/ _tablename_ /inserir.php.
### _Post_
No post mova a linha que define a imagem para o bloco try. Com isso erros serão capturados pelo catch e exibidos na $msg para o usuário.

Além disso, altere o 'issetpostInteger' para a função dbJqueryimage::InserirByFileImagems. Esta função possui dois parâmetros, o primeiro é a conexão e o segundo é o parâmetro $name do $form->fileImagems.
```
if (count($_POST) > 0) {	
    //[...]
    try {
        $registro->setJqueryimage(dbJqueryimage::InserirByFileImagems($Conexao, 'jqueryimage'));
```

### _Form_
No formulário altere o campo $form->selectDb para um $form->fileImagems.

$form->fileImagems possui 4 parâmetros principais: 1) $label o texto do label do campo, por padrão será internacionalizado pela função __(). 2) $name o nome do controle, deve ser o mesmo usado no segundo parâmetro de dbJqueryimage::InserirByFileImagems; 3) $value o valor do campo, deve ser $registro->getJqueryimage(); 4) $validate se o campo será requerido ou não, para inserções recomenda-se que seja obrigatório.
```
$form = new autoform2();
//[..]
    
$form->fileImagems(__('blog.jqueryimage'), 'jqueryimage', $registro->getJqueryimage(), 1);
```

## Editar
Arquivo adm/ _tablename_ /editar.php.
### _Post_
Semelhante a inserir, com diferença que a função a ser chamada será dbJqueryimage::UpdateByFileImagems.
```
if (count($_POST) > 0) {	
    //[...]
    try {
        $registro->setJqueryimage(dbJqueryimage::UpdateByFileImagems($Conexao, 'jqueryimage'));
```

### _Form_
A única deferença é que o parâmetro $validate será '0', ou seja, não será obrigatório alterar a imagem.
```
$form = new autoform2();
//[..]
    
$form->fileImagems(__('blog.jqueryimage'), 'jqueryimage', $registro->getJqueryimage(), 0);
```

## Index - Lista
Arquivo adm/ _tablename_ /templates/lista.html.
Altere a td que possui o valor 'getJqueryimage' para `<img src="objJqueryimage->getSrc(100,70)" />`.
```
<repeat>
        <tr>
            <td>getCod</td>
            [..]
            <td><img src="objJqueryimage->getSrc(100,70)" /></td>
```

## Deletar
Quando deletar um registro que possui uma Jquery Image será necessário também excluir o registro e o arquivo associados. Para isto, realize a operação no seguinte arquivo:

/jquerycms/lib/dataClass/db _Tablename_ .php

Bastando apenas descomentar o código da função Deletar.
```
$obj = new obj _Tablename_ ($Conexao);
$obj->loadByCod($cod);
        
$obj->objJqueryimage()->Delete();
```
*Atenção para o caso de possuir várias associações, em alguns casos não é necessário excluir o registro associado. Como o caso de categorias, para isto, mantenha comentado - ou exclua - códigos de exclusão associadas que não devem ser usados.

# Funções do dbJqueryimage
### dbJqueryimage::InserirByFileImagems($Conexao, $FormFieldNome, $die = false)
Insere uma imagem através de um controle de formulário do tipo $form->fileImagems.

$Conexao: Conexão iniciada nas configurações, apenas enviar o atributo.

$FormFieldNome: Parâmetro $name do $form->fileImagems.

### dbJqueryimage::UpdateByFileImagems($Conexao, $FormFieldNome, $die = false)
Semelhante a função que insere, está altera o arquivo já existente.

### dbJqueryimage::Existe($Conexao, $cod)
Retorna verdadeiro caso a imagem exista e falso caso a imagem não exista.

$cod: Código da imagem a verificar se existe ou não.


### dbJqueryimage::Clonar($Conexao, $cod)
Clona uma imagem para outro código. Pode ser usado quando existe uma necessidade de inserir uma imagem pré-cadastrada que será editada futuramente. Por exemplo, a foto de um usuário, o comportamento inicial é inserir uma imagem previamente conhecida pelo sistema, porem, poderá ser alterada futuramente não alterando a original.

# Funções do objJqueryimage
### getRewriteUrl($fullUrl = false)
Retorna a imagem em tamanho real.

### getSrc($width = 100, $height = 70, $crop = 1, $fullUrl = false)
Obtém o a url da imagem de acordo com os parâmetros:

$width: largura da imagem;
$height: altura da imagem;
$crop: se deve ser realizado um crop ou não (1 = sim; 2 = não);
$fullUrl: se deve ser retornada a url completa.

### getFileName()
Obtém o nomo do arquivo físico.

### getExiste()
Verifica se o arquivo físico existe.
