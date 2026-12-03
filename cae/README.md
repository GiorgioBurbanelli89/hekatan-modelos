# Hekatan CAE · `.hcae`

Simulación de un detalle por elementos finitos. El archivo es un JSON:

```json
{"hekatan_cae":1,"modelo":"placa","params":{"perfil":"IPE","ipe":"IPE 300","N_kN":120,"V_kN":45,"M_kNm":25,"tp_mm":25},"calcular":"lineal"}
```

| campo | valores |
|---|---|
| `hekatan_cae` | siempre `1` |
| `modelo` | `portico` `losa` `solido` `placa` `viga` `soldadura` `nudo` `viga_ha` `nudo_ha` `varilla` `cft` `cftcol` `rcs` `rbs` |
| `params` | solo los parámetros de ese modelo: [lista completa](parametros.md). Lo que no se manda queda en su valor por defecto |
| `calcular` | `"lineal"`, `"no_lineal"` (puede tardar minutos) o `"no"` (solo cargar) |
| `ocultar` / `aislar` | opcional, lista de partes: `["pedestal"]` |
| `campo` | opcional, campo a mostrar: `"von Mises"` |

La app ignora y avisa de los parámetros que no existen, y limita los que se salen de rango. Se abre tocando el archivo, o con **📋 Pegar / Enviar**.
