# Hekatan Geotechnic · `.hgeo`

Estabilidad de taludes y muros por elementos finitos. Texto, una orden por línea, kN y m, comentarios con `#`.

```
margenes xmin=0 xmax=40 fondo=-20
interfaz 0,-9 10,-9 22,-2 40,-2
interfaz 0,-14 20,-13 40,-12.5
suelo LIMO    E=25000 nu=0.3  phi=30 c=15 gamma=19
suelo ARCILLA E=12000 nu=0.35 phi=24 c=25 gamma=18
asignar LIMO en 5,-11
asignar ARCILLA en 20,-16
malla 1.8
etapa peso propio
```

- `interfaz`: línea de un margen al otro, con x creciente. La primera es el terreno y no se cruzan.
- `suelo`: `E` y `c` en kPa, `phi` en grados, `gamma` en kN/m³. Opcionales: `psi`, `gsat`, `modelo=mc` (Mohr-Coulomb).
- `asignar NOMBRE en x,y`: un punto dentro de la capa.
- `malla`: tamaño de elemento en m.
- `etapa NOMBRE q=25 en 24,-2 -> 34,-2`: añade una sobrecarga a la etapa anterior.
- `agua gwt x,y x,y …`: nivel freático.
- `muro HORMIGON x=12 H=4 fuste=0.35 zapata=0.35 talon=1.5 dedo=0.6 emp=0.9`: muro en voladizo (define antes el suelo HORMIGON).
