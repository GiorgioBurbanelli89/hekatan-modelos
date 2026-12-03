# Hekatan CAD · `.dxf`

DXF de texto (R12, `AC1009`), en metros. La app lee `LINE`, `LWPOLYLINE`, `POLYLINE`, `CIRCLE`, `ARC`, `3DFACE`, `SOLID`, `TEXT` y `MTEXT`; lo demás lo ignora.

Capas sugeridas: `EJES`, `COLUMNAS`, `VIGAS`, `TEXTOS`. Es más seguro pedirle a la IA un programa corto que genere el DXF (por ejemplo, con `ezdxf` en Python) que escribirlo a mano.
