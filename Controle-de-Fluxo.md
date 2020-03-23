# Controle de Fluxo

## @while

Avalia seu bloco se sua expressão retornar true. Então, se sua expressão ainda retornar true, ele avaliará seu bloco novamente. Isso continua até que a expressão finalmente retorne false.

```scss
$i: 1;

@while $i <=6 {
  .type-#{$i} {
    font-size: 16 8 $i + px;
  }
  $i: $i + 1;
}
```

## @for

Conta para cima ou para baixo de um número (o resultado da primeira expressão ) para outro (o resultado da segunda) e avalia um bloco para cada número intermediário. Cada número ao longo do caminho é atribuído ao nome da variável. Se tofor usado, o número final é excluído; se throughfor usado, está incluído.

```scss
@for $i from 1 through 6 {
  .item-#{$i} {
    width: 100px * $i;
  }
}
```

## @each

Facilita a emissão de estilos ou a avaliação do código para cada elemento de uma lista ou cada par em um mapa . É ótimo para estilos repetitivos que têm apenas algumas variações entre eles. Geralmente é escrito _@each \<variable> in \<expression> { ... }_, onde a expressão retorna uma lista. O bloco é avaliado para cada elemento da lista, por sua vez, atribuído ao nome da variável.

```scss
$sizes: 40px, 50px, 80px;

@each $size in $sizes {
  .icon-#{$size} {
    font-size: $size;
    height: $size;
    width: $size;
  }
}
```
