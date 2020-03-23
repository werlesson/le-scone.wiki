# Partials

Você pode criar arquivos Sass parciais que contêm pequenos trechos de CSS que podem ser incluídos em outros arquivos Sass. Essa é uma ótima maneira de modularizar seu CSS e ajudar a manter as coisas mais fáceis de manter. Parcial é um arquivo Sass nomeado com um sublinhado à esquerda. Você pode nomear algo como _\_partial.scss_. O sublinhado informa ao Sass que o arquivo é apenas um arquivo parcial e que não deve ser gerado em um arquivo CSS. As parciais sass são usadas com a regra **@use** ou **@import**.

## Exemplo

![Exemplo de partials](https://github.com/werlesson/css-com-sass/blob/master/img/wiki/partials-01.png?raw=true)

![Exemplo de @import](https://github.com/werlesson/css-com-sass/blob/master/img/wiki/partials-02.png?raw=true)

Exemplos retirados [aqui](https://www.w3schools.com/sass/sass_import.asp).