# Hekatan Modelos · cómo crear modelos

**Formatos de texto y ejemplos para escribir modelos —a mano o con una IA como Claude— que abren los programas Hekatan: la IA escribe el modelo y la app calcula.**

### ▶ Pruébalo ya · Try it now
1. Abre un ejemplo de la tabla (p. ej. [puente de 20 m](struct/puente_20m.heks)).
2. Cópialo y pégalo en la app (**📋 Pegar**) o guárdalo con su extensión y ábrelo:
   [Struct](https://giorgioburbanelli89.github.io/hekatan-struct-lineal/workspace/) ·
   [Geotechnic](https://giorgioburbanelli89.github.io/hekatan-geotechnic/) ·
   [Math Studio](https://giorgioburbanelli89.github.io/hekatan-mathstudio-web/) ·
   [LISP](https://giorgioburbanelli89.github.io/hekatan-lisp/)

---

## Español

Aquí solo hay **formatos, instrucciones y ejemplos**. El código de los programas y sus motores de cálculo no están en este repositorio.

| Quiero… | Programa | Archivo | Guía | Ejemplo |
|---|---|---|---|---|
| Edificios, puentes, pórticos, cerchas | Hekatan Struct | `.heks` | [struct](struct/README.md) | [puente de 20 m](struct/puente_20m.heks) |
| Placa base, zapata, losa, nudos, soldadura | Hekatan CAE | `.hcae` | [cae](cae/README.md) | [placa base](cae/placa_base.hcae) |
| Fórmulas y memorias de cálculo | Hekatan Math Studio | `.hmath` | [mathstudio](mathstudio/README.md) | [viga simple](mathstudio/viga_simple.hmath) |
| Hojas de cálculo en texto | Hekatan LISP / Math Studio | `.hlisp` | [lisp](lisp/README.md) | [viga simple](lisp/viga_simple.hlisp) |
| Taludes y muros | Hekatan Geotechnic | `.hgeo` | [geotechnic](geotechnic/README.md) | [ladera](geotechnic/ladera.hgeo) |
| Planos 2D | Hekatan CAD | `.dxf` | [cad](cad/README.md) | [planta](cad/planta.dxf) |
| Modelo 3D BIM | Hekatan CAD | `.ifc` | [ifc](ifc/README.md) | [pórtico](ifc/portico.ifc) |

### Desde el celular con una IA
1. Copia [INSTRUCCIONES_PARA_IA.txt](INSTRUCCIONES_PARA_IA.txt) y pégalo como instrucciones de la IA (en Claude Console, «Sistema»). Las apps Struct, Geotechnic y Math Studio también lo copian con el botón 🤖.
2. Pide tu modelo: «pórtico de 2 pisos, luz 6 m, 20 kN/m».
3. Copia el bloque que responde y toca **📋 Pegar** en la app, o guárdalo con su extensión y ábrelo.

### Reglas para la IA
- No inventes resultados: los calcula la app.
- Usa solo los comandos de cada guía y escribe el archivo completo, sin «etc.».
- Di qué datos supusiste y en qué unidades.

### Cómo se verifica
Los ejemplos se abrieron en las apps de Android el 2026-12-03.

---

## English

**Plain-text formats and examples to write models — by hand or with an AI such as Claude — that the Hekatan apps open: the AI writes the model, the app computes it.**

- One guide and one example per app (table above): Struct `.heks`, CAE `.hcae`, Math Studio `.hmath`, LISP `.hlisp`, Geotechnic `.hgeo`, CAD `.dxf` / `.ifc`.
- Paste [INSTRUCCIONES_PARA_IA.txt](INSTRUCCIONES_PARA_IA.txt) as the AI's system prompt, ask for your model, then paste the answer into the app with **📋 Pegar**.
- Rules for the AI: never invent results, use only the documented commands, state every assumption and unit.
- Only formats and examples live here; no app source code or solvers. Guides are in Spanish.

---

## Familia Hekatan · Hekatan family
| Programa | Para qué · What for | Abrir |
|---|---|---|
| **Hekatan Struct** | Estructuras FEM · structural FEM | [web](https://giorgioburbanelli89.github.io/hekatan-struct-lineal/workspace/) |
| **Hekatan Geotechnic** | Taludes y muros (GeoFEM) · slopes & walls | [web](https://giorgioburbanelli89.github.io/hekatan-geotechnic/) |
| **Hekatan CAE (demos)** | Conexiones y piezas, resultados ya calculados · connections, precomputed results | [web](https://giorgioburbanelli89.github.io/hekatan-cae-demos/) |
| **Hekatan LISP** | Hojas de cálculo simbólicas · symbolic worksheets | [web](https://giorgioburbanelli89.github.io/hekatan-lisp/) |
| **Hekatan Math Studio** | Ecuaciones por nodos, simbólico, CAD · node-based equations | [web](https://giorgioburbanelli89.github.io/hekatan-mathstudio-web/) |
| **Hekatan Lab** | MATLAB `.m` → reporte · MATLAB `.m` → report | [web](https://giorgioburbanelli89.github.io/hekatan-lab/) · [Windows](https://github.com/GiorgioBurbanelli89/hekatan-lab/releases/latest) |
| **Hekatan Code** | Una hoja en 20+ lenguajes · one sheet, 20+ languages | [web](https://giorgioburbanelli89.github.io/hekatan-code/) |
| **Hekatan Modelos** | Formatos de archivo para escribir modelos (también con IA) · file formats | [repo](https://github.com/GiorgioBurbanelli89/hekatan-modelos) |

## Canales · Channels
[YouTube @hekatanengineers](https://www.youtube.com/@hekatanengineers) ·
[Telegram Hekatan Struct](https://t.me/+O8LNWA-kfuszZmI5) ·
[Telegram Hekatan Engineers](https://t.me/+q4ncaHE85t43Yjgx) ·
[LinkedIn — Jorge Burbano](https://www.linkedin.com/in/jorge-burbano-037444113/) ·
[TikTok @hekatan.engineers](https://www.tiktok.com/@hekatan.engineers)

## Aviso · Notice
Son una ayuda de ingeniería: la verificación con la norma y la firma son del ingeniero responsable.
