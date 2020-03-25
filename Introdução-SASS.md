# Introdução ao SASS

![Logo do SASS][sass-image]

[**SASS**][sass] _(em inglês, "syntactically awesome stylesheets", ou "folhas de estilo sintaticamente incríveis")_ é um pré-processador de CSS que adiciona capacidade de uma linguagem de programação no CSS. Esta ferramenta facilita bastante o desenvolvimento da folha de estilo de um projeto, pois com a capacidade de programação, permite agilizar esse processo, diminuindo linhas de código, diminuindo o tamanho do arquivo e uma maior agilidade, economizando tempo.

Sobre o uso desta ferramenta, cabe destacar que há uma espécie de dois padrões de uso: SASS e SCSS. **SASS** foi a primeira forma de uso e é baseado na identação e ausência de chave e ponto e vírgula. Já o **SCSS** é mais parecido com o CSS, usando ponto e vírgula e chave. SCSS permite uma melhor visualização e evita erros baseados em identação incorreta.

SASS

```sass
div
  background-color: blue
  padding: 10px
  margin-left: 8px
  p
    line-height: 15px
```

SCSS

```scss
div {
  background-color: blue;
  padding: 10px;
  margin-left: 8px;
  p {
    line-height: 15px;
  }
}
```

## Instalação

A ferramenta pode ser instalada de maneira local, em caso de uso de controle de dependências, e também de forma global. Para instalação global, basta colocar o parâmetro _-g_ no final do comando de instalação: 

```zsh
npm i sass
```

## Utilização

Há a possibilidade de selecionar apenas um arquivo para a conversão, como também uma pasta inteira. Para facilitar o trabalho, a conversão de todos os arquivos de determinada pasta é a melhor opção. Para facilitar ainda mais, há um parâmetro no comando de pré-processamento que detecta qualquer modificação no arquivo de SASS e faz a conversão de forma automática, o _--watch_.

```scss
sass --watch PATH_PASTA_ORIGEM:PATH_PASTA_DESTINO
```

Há ainda a possibilidade de converter os arquivos já minificados, basta acrescentar o parâmetro _-- style compressed_.

```scss
sass --watch PATH_PASTA_ORIGEM:PATH_PASTA_DESTINO --style compressed
```

[sass]: https://sass-lang.com/
[sass-image]: https://raw.githubusercontent.com/werlesson/le-scone/master/img/wiki/header.png
