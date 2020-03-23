## Variáveis

Pense nas variáveis como uma maneira de armazenar as informações que você deseja reutilizar em toda a folha de estilo. Você pode armazenar itens como cores, pilhas de fontes ou qualquer valor CSS que achar que deseja reutilizar. Sass usa o símbolo \$ para transformar algo em variável. Aqui está um exemplo:

```scss
$font-stack: Helvetica, sans-serif;
$primary-color: #333;

body {
  font: 100% $font-stack;
  color: $primary-color;
}
```
