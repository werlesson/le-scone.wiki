# Extend

Estende as propriedades de um item ao outro que recebe a extensão, da seguinte forma:

### SCSS

```scss
.erro {
  color: red;
  font-weight: bold;
}

.button-erro {
  @extend .erro;
  color: blue;
  padding: 20px;
}
```

### CSS

```css
.erro,
.button-erro {
  color: red;
  font-weight: bold;
}

.button-erro {
  color: blue;
  padding: 20px;
}
```