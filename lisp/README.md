# Hojas en texto · `.hlisp`

```
#numerico
#: Viga simplemente apoyada, kN y m
w = 30
L = 20
M = w * L^2 / 8
```

- `#numerico` en la primera línea; `#:` escribe un párrafo de texto.
- `nombre = expresión` define y muestra la fórmula con su resultado.
- Operadores `+ - * / ^`, `sqrt() sin() cos() abs()`. La multiplicación siempre con `*`.
- Matrices `[4, 1; 1, 3]`, `inv(A)`, `det(A)`, transpuesta `A'`, sistema `A \ b`.
- Bucles `for i = 1:n … end` y `while condición … end`. `#hide` y `#show` ocultan y vuelven a mostrar.
