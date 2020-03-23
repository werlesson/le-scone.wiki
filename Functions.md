# Functions

Há funções nativas do sass e também há a possibilidade de criar novas funções. Entre as funções nativas, tem-se, por exemplo:

- lighten: Deixa a cor mais clara

```scss
a {
  background: lighten(#eee, 20%);
}
```

- darken: Deixa a cor mais escura

```scss
a {
  background: darken(#eee, 20%);
}
```

- transparentize: Manipula a opacidade da cor

```scss
a {
  background: transparentize(#eee, 20%);
}
```

- round: Arredonda para inteiro os valores em decimal

```scss
a {
  width: round(100px / 3);
}
```

## Criar funções

Também há a possibilidade de criar funções, como no exemplo abaixo:

```scss
@function em($pixels, $contexto: 16) {
  @return ($pixels / $contexto) * 1em;
}

p {
  font-size: em(24px); // return 1.5em;
}
```
