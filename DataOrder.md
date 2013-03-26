O dataOrder é a classe de ordenação para consultas. A sintaxe dele é:

```
$orderBy = new dataOrder($field, $orientation);
```

E pode ser usada assim:

```
$orderBy = new dataOrder(dbCategoria::_cod, "ASC");
```

## Resultados Randômicos

```
$orderBy = new dataOrder("RAND ()");
```