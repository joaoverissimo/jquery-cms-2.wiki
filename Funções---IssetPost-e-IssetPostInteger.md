Essas funções evitam erros caso o post não contenha a key desejada

## issetpost 
A função issetpost retorna o valor de uma key da superglobal $_POST. Por exemplo:

> $_POST = array('titulo' => 'teste da função');

```
echo issetpost('titulo');
//output: teste da função
```

## issetpostInteger
Semelhante a issetpost, porem retorna um inteiro. O controle de formulário checkbox deve ser recebido através dessa função, pois retorna "on" e issetpostInteger trata isso como true.

> $_POST = array('chekbox_ativo' => 'on');

```
echo issetpostInteger('chekbox_ativo');
//output: 1
```