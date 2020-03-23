# Condicionais

controla se seu bloco é avaliado ou não (incluindo a emissão de estilos como CSS). A expressão geralmente retorna trueoufalse - se a expressão retornar true, o bloco será avaliado e, se a expressão retornar false, não será. _@if_, _@else if_ e _@else_.

```scss
@mixin triangle($size, $color, $direction) {
  height: 0;
  width: 0;

  border-color: transparent;
  border-style: solid;
  border-width: $size / 2;

  @if $direction == up {
    border-bottom-color: $color;
  } @else if $direction == right {
    border-left-color: $color;
  } @else if $direction == down {
    border-top-color: $color;
  } @else if $direction == left {
    border-right-color: $color;
  } @else {
    @error "Unknown direction #{$direction}.";
  }
}

.next {
  @include triangle(5px, black, right);
}
```

