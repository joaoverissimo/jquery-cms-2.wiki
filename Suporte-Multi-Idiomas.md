O sistema permite suporte a multi-idiomas. O interpretador lê todos os arquivos .csv na pasta /locale/lang-atual/.

## A função __("key");
A função __('categoria.titulo') irá retornar o valor da key `categoria.titulo` do arquivo `/locale/pt-br/categoria.csv`, caso exista. Se não existir, retornará o valor da key.

## As funções de três linguas
Em projetos aplicados do Jquerycms é comum que o site seja desenvolvido em três idiomas seguindo o padrão de campos: titulopt, tituloes e tituloen. Nesse caso o objeto recebe uma função chamada `getTitulo()` que obterá a língua atual e seu respectivo campo:

```
public function getTitulo() {
        $s = "";
        $lang = internacionalizacao::getCurrentLang();
        if ($lang == "pt-br") {
            $s = $this->getTitulopt();
        } elseif ($lang == "es") {
            $s = $this->getTituloes();
        } elseif ($lang == "en") {
            $s = $this->getTituloen();
        }

        if (!$s) {
            return $this->getTitulopt();
        }

        return $s;
    }
```