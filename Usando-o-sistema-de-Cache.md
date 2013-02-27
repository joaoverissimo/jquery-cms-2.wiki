# Visão Geral
Para usar este recurso apenas acrescentar ao início do seu código
```
    <?php
    require_once 'jquerycms/config.php';

    $cache = new SimpleCachePhp(__FILE__);
    ?>
```

E isto no final:

```
    <?php $cache->CacheEnd(); ?>
```


## Supondo
Por exemplo, imagine que você tem a seguinte página php (sem cache):

```
    <?php
    require_once 'jquerycms/config.php';

    //[..]
    ?>
    <html>
        <head>
            <title></title>
            <meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
        </head>
        <body>
            <h1>hello world</h1>
            <p>Now is <?php echo date('d/m/Y h:i:s'); ?></p>
        </body>
    </html>
```
## Exemplo
O código ficaria: 

```
    <?php
    require_once 'jquerycms/config.php';
    $cache = new SimpleCachePhp(__FILE__);

    //[..]
    ?>
    <html>
        <head>
            <title></title>
            <meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
        </head>
        <body>
            <h1>hello world</h1>
            <p>Now is <?php echo date('d/m/Y h:i:s'); ?></p>
        </body>
    </html>
    
    <?php $cache->CacheEnd(); ?>
```
    