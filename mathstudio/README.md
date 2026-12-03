# Hekatan Math Studio: la matemática

Para deducciones, fórmulas, comprobaciones a mano y memorias de cálculo. Entrega un ARCHIVO con extensión `.hmath` (créalo como archivo para descargar; si no puedes crear archivos, pon su contenido en un bloque de código). El usuario lo abre en el celular con «Abrir con → Math Studio».

Es JSON en UTF-8:

```json
{"formato":"hmath 1","eq":16,"txt":12,"gap":0,"fmt":0,"items":[
 {"t":"texto","text":"Viga simplemente apoyada","titulo":true},
 {"t":"texto","text":"Datos en kN y m:","titulo":false},
 {"t":"eq","codigo":"w = 30\nL = 20\nE = 200000000\nI = 0.004","modo":0},
 {"t":"texto","text":"La flecha máxima está en el centro:","titulo":false},
 {"t":"eq","codigo":"δ = 5*w*L^4/(384*E*I)\nδ","modo":0},
 {"t":"eq","codigo":"fplot(w*x*(L - x)/2, [0, 20])","modo":0}
]}
```

Reglas probadas:
- `texto`: prosa. `titulo: true` para encabezados. Sin Markdown ni LaTeX.
- `eq`: una o varias líneas separadas por `\n`, siempre con `"modo":0`. `nombre = expresión` define; el `nombre` solo en otra línea muestra su valor.
- Define cada variable antes de usarla. No reutilices un nombre para dos cosas.
- Operadores `+ - * / ^`, paréntesis, `sqrt() abs() sin() cos() tan() exp() ln() max() min()`. Multiplicación siempre con `*`.
- Subíndices con guion bajo: `M_u`, `V_c`. Letras griegas directas: `δ`, `σ`, `φ`.
- Matrices `[1,2; 3,4]`, `transpose(A)`, `lsolve(K, F)`. Bucles `for i = 1:3` … `end`.
- Gráfica: `fplot(expresión en x, [desde, hasta])`, con los límites como números.
- Números con punto decimal. Escribe las unidades en el texto, no en la ecuación.
- Orden: datos → fórmula con símbolos → resultado. Primero lo simbólico, después los números, y explica el porqué en lenguaje simple.
- No escribas tú los resultados en el texto: los calcula la hoja.
