# Mixin

Um mixin permite fazer grupos de declarações CSS que você deseja reutilizar em todo o site. Você pode até passar valores para tornar sua mixagem mais flexível.

## Ajuda com prefixos

Um bom uso de um mixin é para prefixos de fornecedores. Aqui está um exemplo para _transform_.

```scss
@mixin transform($property) {
  -webkit-transform: $property;
  -ms-transform: $property;
  transform: $property;
}
.box {
  @include transform(rotate(30deg));
}
```

## Mixin dentro de Mixin

```scss
@mixin title {
  font-weight: bold;
  font-family: monospace;
}
@mixin text-large {
  font-size: 4em;
  line-height: 1;
}

@mixin title-large {
  @include title;
  @include text-large;
}

h1 {
  @include title-large;
}
```

## Argumentos

```scss
@mixin color-text($color) {
  color: $color;
}

p {
  @include color-text(#ccc);
}
```

### Mais argumentos

```scss
@mixin color-text($color, $size) {
  font-size: $size;
  color: $color;
}

p {
  @include color-text(#ccc, 12px);
}
```

### Valor default

```scss
@mixin color-text($color, $size: 36px) {
  font-size: $size;
  color: $color;
}

p {
  @include color-text(#ccc);
}
```

### Argumentos '...'

Todos os argumentos vão para um espaço só

```scss
@mixin box-shadow($shadow) {
  -webkit-box-shadow: $shadow;
  -ms-box-shadow: $shadow;
  box-shadow: $shadow;
}
.section {
  @include box-shadow(
    5px 5px 0 0 rgba(0, 0, 0, 0.5),
    5px 5px 0 0 rgba(0, 0, 0, 0.5),
    5px 5px 0 0 rgba(0, 0, 0, 0.5)
  );
}
```

## Content

### SCSS

```scss
@mixin mobile {
  @media (max-width: 600px) {
    @content;
  }
}

p {
  color: blue;
  @include mobile {
    color: green;
  }
}
```

### CSS

```css
p {
  color: blue;
}

@media (max-width: 600px) {
  p {
    color: green;
  }
}
```
