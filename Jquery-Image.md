O Jquery Image é o recurso de imagens do sistema Jquery Cms. Será necessário adicionar um relacionamento no banco de dados.
![Relacionamento](https://da04e8f1-a-62cb3a1a-s-sites.googlegroups.com/site/jquerycms/home/jquery-image.png?attachauth=ANoY7co9vGhjZvEB4eIYALAhfx0IwDW49gMkMqV2VN44ygQKrVhBqujmCZEuUPB4ecJEd0YBT7PHTVbqrVFw7Gd9B8BxVSJM6Ga7gZTsY-e9WoJQv1J2AMUDB9DFE4WfAE-hDuVVggf_nTT1J_pq84k0T2QFI8v-mqauy5oMsCgZO1tw9h1KOoxYhWvENN9H-5eWq0QiWKhEbc1GFVm1OlUtNaY0WWO8Qg%3D%3D&attredirects=0)

# Alterando o admin

## Inserir
### _Post_
No post mova a linha que define a imagem para o bloco try. Com isso erros serão capturados pelo catch e exibidos na $msg para o usuário.

Além disso, altere o 'issetpostInteger' para a função dbJqueryimage::UpdateByFileImagems. Esta função possui dois parâmetros, o primeiro é a conexão e o segundo é o parâmetro $name do $form->fileImagems.
```
if (count($_POST) > 0) {	
    //[...]
    try {
        $registro->setJqueryimage(dbJqueryimage::UpdateByFileImagems($Conexao, 'jqueryimage'));
```

### _Form_
No formulário altere o campo $form->selectDb para um $form->fileImagems.

$form->fileImagems possui 4 parâmetros principais: 1) $label o texto do label do campo, por padrão será internacionalizado pela função __(). 2) $name o nome do controle, deve ser o mesmo usado no segundo parâmetro de dbJqueryimage::UpdateByFileImagems; 3) $value o valor do campo, deve ser $registro->getJqueryimage(); 4) $validate se o campo será requerido ou não, para inserções recomenda-se que seja obrigatório.