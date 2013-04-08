# Visão Geral

## A página de inserção
Para facilitar a visualização do código, as linhas que são inseridas por padrão serão comentadas (não comente em seu código).

Com `$ctrl = new CtrlMapaPontoLatLng(...);` é instânciado um novo objeto do tipo CtrlMapaPontoLatLng. E `$ctrl->loadByParams` inicia o mapa por um endereço. Quando se está inserindo não se sabe o endereço atual.

No post, `$ctrl->SaveByPost()` faz que o controle salve os valores enviados através do post em um registro. Enquanto `$ctrl->codPontoMapa` é o cod do registro inserido na tabela locMapaPonto. 

```
<?php
//[...]

//$registro = new objNoticia($Conexao);
$ctrl = new CtrlMapaPontoLatLng($Conexao, "mapa");
$ctrl->loadByParams("SC", 'Palhoça', 'Pedra Branca', '', '');

//POST
if (count($_POST) > 0) {
    //[...]
    try {
        $ctrl->SaveByPost();
        $registro->setMapa($ctrl->codPontoMapa);
        //$exec = $registro->Save();

        //[...]

//FORM
//$form = new autoform2();
//[...]

$form->insertHtml($ctrl->getCtrl());

//[...]

        <?php //include '../lib/masterpage/head.php'; ?>
        <?php //echo $form->getHead(); ?>
        <?php echo $ctrl->getHead(); ?>
    [...]
```

## A página de edição
```
<?php
//[...]
//$registro->loadByCod($_GET["cod"]);

$ctrl = new CtrlMapaPontoView($Conexao, "mapa");
$ctrl->loadByCod($registro->getLocmapaponto());

//POST
//[...]

    //try {
        $ctrl->SaveByPost();
        $registro->setMapa($ctrl->codPontoMapa);
        //$exec = $registro->Save();
        //[...]

    }
}

//FORM
//$form = new autoform2();
//[...]
$form->insertHtml($ctrl->getCtrl());
//[...]
        <?php //include '../lib/masterpage/head.php'; ?>
        <?php //echo $form->getHead(); ?>
        <?php echo $ctrl->getHead(); ?>
//[...]
```

## Obtendo o mapa

### getGmapsSiples

Obtem o mapa.

```
$registro->objMapa()->getGmapsSiples($title, $zoom, $height, $scrollwheel, $addJsMapsApi);
```

* $title: define o titulo do marker (str);
* $zoom: o zoom aplicado ao mapa (int);
* $height: a altura em px (int);
* $scrollwheel: se o netscroll (rodinha) do mouse estará ativa sob o mapa (boolean);
* $addJsMapsApi: adicionar o link para o javascript gmaps api - definir false caso mais de um mapa por página - (boolean);

### getGmapsStreetView

Obtem o panorama (street view):

```
$registro->objMapa()->getGmapsStreetView($height, $addJsMapsApi);
```

* $height: altura em px (int);
* $addJsMapsApi: * $addJsMapsApi: adicionar o link para o javascript gmaps api;

## Alterando o mapa via jquery

Simulando que tenhamos um campo estado e cidade, e um mapa. Ao alterar o campo cidade o mapa deve refletir a cidade:

O controle: 

```
$CtrlMapaPonto = new CtrlMapaPontoLatLng($Conexao);
$CtrlMapaPonto->loadByParams("DF", "Brasilia", "", "", "");
```

Em js:

```
        <script>
            $(document).ready(function(){
                $('#ctrlloc_numero').change(function(){
                    var cidade = $("#ctrlloc_cidade option:selected").text();                
                    var estado = $("#ctrlloc_estado option:selected").text();
                    var bairro = $("#ctrlloc_bairro option:selected").text();
                    var rua = $("#ctrlloc_rua").val();
                    var numero = $('#ctrlloc_numero').val();
                    
                    //rua nome, 5 - Canasvieiras, Florianópolis - SC, Brasil                    
                    var locmapaaddress = rua + ',' + numero + '-' + bairro + ', ' + cidade + ' - ' + estado + ', Brasil';
                    var locmapageocoder = new google.maps.Geocoder();
                    locmapageocoder.geocode( { 'address': locmapaaddress}, function(results, status) {
                        if (status == google.maps.GeocoderStatus.OK) {
                            locmapamap.setCenter(results[0].geometry.location);
                            locmapamarker.setPosition(results[0].geometry.location);
                            locmapapanorama.setPosition(results[0].geometry.location);
                            
                            $('#locmapalat').val(results[0].geometry.location.lat());
                            $('#locmapalng').val(results[0].geometry.location.lng());
                        }
                    }); 
                });
            });
        </script>
```