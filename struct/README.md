# Hekatan Struct: edificios, puentes, pórticos y cerchas

Para análisis estructural de barras, losas y muros. Entrega un ARCHIVO de texto con extensión `.heks` (créalo como archivo para descargar; si no puedes, pon su contenido en un bloque de código). El usuario lo abre con «Abrir con → Struct» y la app calcula sola.

Un comando por línea, unidades kN y m, Z hacia arriba. Comentarios en líneas propias que empiezan con `#`.

```
node <id> <x> <y> <z>
frame <id> <nI> <nJ> <E> <A> <I22> <I33> [<J> <nu> <rho>]
shell <id> <n1> <n2> <n3> <n4> <espesor> <E>
support <nudo> fixed | pinned | roller
support <nudo> <ux> <uy> <uz> <rx> <ry> <rz>
load <nudo> <Fx> <Fy> <Fz> <Mx> <My> <Mz>
frameload <barra> <wx> <wy> <wz>
areaload <shell> <q>
selfweight 1
solve
```

- `E` en kN/m²: hormigón `25e6`, acero `2e8`. `A` en m², `I` en m⁴.
- En una viga horizontal, `I33` es la inercia FUERTE (flexión por gravedad) e `I22` la débil. Para b×h: `I33 = b·h³/12`, `I22 = h·b³/12`. No las cruces.
- `J` (m⁴), `nu` y `rho` (t/m³) son opcionales; sin ellos es hormigón (`rho` 2.45). Con acero y `selfweight 1` hay que darlos: `nu` 0.3 y `rho` 7.85.
- Gravedad = negativa: `frameload 2 0 0 -20`, `areaload 1 -10`.
- `support` con seis números: 1 = fijo, 0 = libre.
- Nudos en orden de giro en los `shell`. Una losa se apoya solo en los nudos que comparte con las vigas.
- Parte las vigas en 4 tramos o más (puentes: 10) para ver la flecha: los resultados son en los nudos.
- `solve` al final, siempre. No uses comandos que no estén en esta lista.
- Secciones frecuentes: columna 40×40 `0.16 0.002133 0.002133`; viga 30×50 `0.15 0.001125 0.003125`.
- Usa numeración ordenada y genera todos los nudos y barras, sin «etc.».

Puente de ejemplo (viga de acero de 20 m simplemente apoyada, 30 kN/m):

```
node 1 0 0 0
node 2 2 0 0
node 3 4 0 0
node 4 6 0 0
node 5 8 0 0
node 6 10 0 0
node 7 12 0 0
node 8 14 0 0
node 9 16 0 0
node 10 18 0 0
node 11 20 0 0
frame 1 1 2 2e8 0.03 0.0004 0.004
frame 2 2 3 2e8 0.03 0.0004 0.004
frame 3 3 4 2e8 0.03 0.0004 0.004
frame 4 4 5 2e8 0.03 0.0004 0.004
frame 5 5 6 2e8 0.03 0.0004 0.004
frame 6 6 7 2e8 0.03 0.0004 0.004
frame 7 7 8 2e8 0.03 0.0004 0.004
frame 8 8 9 2e8 0.03 0.0004 0.004
frame 9 9 10 2e8 0.03 0.0004 0.004
frame 10 10 11 2e8 0.03 0.0004 0.004
support 1 1 1 1 1 0 0
support 11 0 1 1 0 0 0
frameload 1 0 0 -30
frameload 2 0 0 -30
frameload 3 0 0 -30
frameload 4 0 0 -30
frameload 5 0 0 -30
frameload 6 0 0 -30
frameload 7 0 0 -30
frameload 8 0 0 -30
frameload 9 0 0 -30
frameload 10 0 0 -30
solve
```

Di al usuario qué debe comprobar en la app: que la suma de reacciones verticales sea igual a la carga total (calcúlala tú a mano) y que la deformada tenga sentido. No inventes momentos, derivas ni periodos: salen de la app. Struct calcula; el diseño por norma y la firma son del ingeniero.
