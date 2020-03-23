# Import

O Sass estende a regra @import do CSS com a capacidade de importar folhas de estilo Sass e CSS, fornecendo acesso a mixins, funções e variáveis e combinando o CSS de várias folhas de estilo. Diferente das importações simples de CSS, que exigem que o navegador faça várias solicitações HTTP à medida que processa sua página, as importações do Sass são tratadas inteiramente durante a compilação.

### Individual

```scss
@import "variables";
```

### Múltiplos

```scss
@import "variables", "colors";
```
