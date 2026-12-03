# Hekatan · cómo crear modelos

Formatos de archivo y ejemplos para que tú, o una IA como Claude, escriban modelos que abren los programas **Hekatan** en el celular. Es el papel que cumple la API en otros programas, pero con archivos de texto: **la IA escribe el modelo y la app calcula**.

Aquí solo hay formatos, instrucciones y ejemplos. El código de los programas y sus motores de cálculo no están en este repositorio.

| Quiero… | Programa | Archivo | Guía | Ejemplo |
|---|---|---|---|---|
| Edificios, puentes, pórticos, cerchas | Hekatan Struct | `.heks` | [struct](struct/README.md) | [puente de 20 m](struct/puente_20m.heks) |
| Placa base, zapata, losa, nudos, soldadura | Hekatan CAE | `.hcae` | [cae](cae/README.md) | [placa base](cae/placa_base.hcae) |
| Fórmulas y memorias de cálculo | Hekatan Math Studio | `.hmath` | [mathstudio](mathstudio/README.md) | [viga simple](mathstudio/viga_simple.hmath) |
| Hojas de cálculo en texto | Hekatan LISP / Math Studio | `.hlisp` | [lisp](lisp/README.md) | [viga simple](lisp/viga_simple.hlisp) |
| Taludes y muros | Hekatan Geotechnic | `.hgeo` | [geotechnic](geotechnic/README.md) | [ladera](geotechnic/ladera.hgeo) |
| Planos 2D | Hekatan CAD | `.dxf` | [cad](cad/README.md) | [planta](cad/planta.dxf) |
| Modelo 3D BIM | Hekatan CAD | `.ifc` | [ifc](ifc/README.md) | [pórtico](ifc/portico.ifc) |

## Desde el celular con una IA
1. Copia [INSTRUCCIONES_PARA_IA.txt](INSTRUCCIONES_PARA_IA.txt) y pégalo como instrucciones de la IA (en Claude Console, «Sistema»). Las apps Struct, Geotechnic y Math Studio también lo copian con el botón 🤖.
2. Pide tu modelo: «pórtico de 2 pisos, luz 6 m, 20 kN/m».
3. Copia el bloque que responde y toca **📋 Pegar** en la app, o guárdalo con su extensión y ábrelo.

## Reglas para la IA
- No inventes resultados: los calcula la app.
- Usa solo los comandos de cada guía y escribe el archivo completo, sin «etc.».
- Di qué datos supusiste y en qué unidades.

Los ejemplos se abrieron en las apps de Android el 2026-12-03. Son una ayuda de ingeniería: la verificación con la norma y la firma son del ingeniero responsable.
