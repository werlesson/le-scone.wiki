# Mixins e Variáveis do Projeto

## Variáveis

As variáveis do projeto estão divididas em cores, fonts ...

```scss
// Cores
$bege-claro: #edece4;
$bege-medio: #cbc6b9;
$bege-escuro: #988c77;
$cinza: #2a2426;
$verde: #1ab912;

// Fontes
$fonte-1: "PT Mono", monospace;
$fonte-2: "Aref Ruqaa", serif;

```

## Mixins

#### Transformação de _pixel_ em _rem_
```scss
@function rem($pixel, $contexto: 16) {
  @return $pixel / $contexto * 1rem;
}
```
#### Tipografias

```scss
@mixin tipo-1($size) {
  font-family: $fonte-1;
  @if $size == 18 {
    font-size: rem(18);
    line-height: rem(30, 18);
  }
}

@mixin tipo-2($size) {
  font-family: $fonte-2;
  @if $size == 18 {
    font-size: rem(18);
    line-height: rem(30, 18);
  } @else if $size == 24 {
    font-size: rem(24);
    line-height: rem(30, 24);
  }
}
```

#### Sombra

```scss
@mixin box-shadow($shadow...) {
  -webkit-box-shadow: $shadow;
  -moz-box-shadow: $shadow;
  box-shadow: $shadow;
}
```

## Grid

#### Variáveis do grid

```scss
$cols: 12;
$gutter: 20px;
$l-device: 1200px;
$m-device: 760px;
$s-device: 480px;
```

#### Mixins do grid 

##### Media-queries

```scss
@mixin d($size) {
  @if $size == l {
    @media screen and (min-width: $l-device) {
      @content;
    }
  } @else if $size == m {
    @media screen and (min-width: $m-device) and (max-width: $l-device - 1) {
      @content;
    }
  } @else if $size == s {
    @media screen and (max-width: $m-device - 1) {
      @content;
    }
  }
}
```

##### Estrutura de grid

```scss

@mixin grid-structure {
  float: left;
  min-height: 1px;
  margin-left: $gutter / 2;
  margin-right: $gutter / 2;
  @include d(s) {
    width: 100%;
    float: none;
    margin-left: 0px;
    margin-right: 0px;
  }
}
```

##### Clearfix

```scss
@mixin clearfix {
  &::after,
  &::before {
    content: "";
    display: table;
    clear: both;
  }
}
```

##### Container

```scss
@mixin container {
  max-width: $l-device;
  margin: 0px auto;
  position: relative;
  @include d(m) {
    max-width: $m-device;
  }
  @include d(s) {
    max-width: $s-device;
    padding-left: 10px;
    padding-right: 10px;
  }
  @include clearfix;
}
```

##### Linha

```scss
@mixin row {
  position: relative;
  margin-left: -$gutter/2;
  margin-right: -$gutter/2;
  @include d(s) {
    margin-left: 0px;
    margin-right: 0px;
  }
  @include clearfix;
}
```


#### Função

```scss
@function grid($col, $offset: false) {
  $width: $col / $cols * 100 + "%";
  $result: calc(#{$width} - #{$gutter});
  @if $offset == offset {
    $gutter: $gutter / 2;
    $result: calc(#{$width} + #{$gutter});
  }
  @return $result;
}
```