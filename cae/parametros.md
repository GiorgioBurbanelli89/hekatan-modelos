# Parámetros de Hekatan CAE

Generado desde la propia app (v0.9). Solo valen estos nombres. La unidad va en el rótulo o en el sufijo del nombre (`_mm`, `_kN`, `_MPa`).
Si un rango no aparece, la app no lo limita: usa valores de ingeniería razonables.

## `portico` — Pórtico 3D de vigas y columnas

Cálculo: lineal.

| parámetro | qué es | por defecto | rango u opciones |
|---|---|---|---|
| `vanos_x` | Vanos en X | `2` | 1 … 6 |
| `luz_x` | Luz X (m) | `6` | 2 … 12 |
| `vanos_y` | Vanos en Y | `1` | 0 … 4 |
| `luz_y` | Luz Y (m) | `5` | 2 … 12 |
| `pisos` | Pisos | `2` | 1 … 10 |
| `altura` | Altura de piso (m) | `3` | 2.4 … 6 |
| `col_b` | Columna b (cm) | `40` | 20 … 100 |
| `col_h` | Columna h (cm) | `40` | 20 … 100 |
| `viga_b` | Viga b (cm) | `30` | 20 … 80 |
| `viga_h` | Viga h (cm) | `50` | 25 … 120 |
| `E_MPa` | E (MPa) | `25000` | 10000 … 50000 |
| `nu` | ν | `0.2` | 0 … 0.45 |
| `q_D` | D vigas (kN/m) | `12` | 0 … 80 |
| `q_L` | L vigas (kN/m) | `8` | 0 … 80 |
| `H_E` | E lateral techo (kN) | `60` | 0 … 600 |
| `peso_propio` | Peso propio (en D) | `true` | true · false |
| `combo` | Combinación | `"D + L + E (servicio)"` | "D + L + E (servicio)" · "D" · "D + L" · "1.4 D" · "1.2 D + 1.6 L" · "1.2 D + 1.0 L + 1.0 E" · "0.9 D + 1.0 E" |
| `div` | Elementos por barra | `4` | 1 … 10 |

## `placa` — Placa base de columna con pedestal, anclajes con arandela y soldadura

Cálculo: lineal y no lineal con daño del hormigón.

| parámetro | qué es | por defecto | rango u opciones |
|---|---|---|---|
| `perfil` | Perfil | `"IPE"` | "IPE" · "I" · "tubo" · "CFT" |
| `ipe` | IPE | `"IPE 200"` | "IPE 100" · "IPE 120" · "IPE 140" · "IPE 160" · "IPE 180" · "IPE 200" · "IPE 220" · "IPE 240" · "IPE 270" · "IPE 300" |
| `h_mm` | h (mm) | `200` | 80 … 600 |
| `bf_mm` | b_f (mm) | `100` | 50 … 400 |
| `tf_mm` | t_f (mm) | `8.5` | 4 … 40 |
| `tw_mm` | t_w (mm) | `5.6` | 3 … 30 |
| `B_tubo_mm` | Lado B (mm) | `150` | 60 … 400 |
| `t_tubo_mm` | Espesor t (mm) | `8` | 3 … 25 |
| `H_col_m` | Altura modelada (m) | `0.5` | 0.3 … 1.5 |
| `pernos` | Con pernos (no = adherencia perfecta) | `true` | true · false |
| `d_sc_mm` | Diámetro (mm) | `13` | 10 · 13 · 16 · 19 |
| `hs_sc_mm` | Largo h_s (mm) | `60` | 40 … 150 |
| `s_sc_mm` | Separación vertical (mm) | `100` | 50 … 300 |
| `nc_sc` | Pernos por cara y fila | `1` | 1 · 2 |
| `Fu_sc_MPa` | Fu del perno (MPa) | `450` | 400 … 600 |
| `N_kN` | N compresión + (kN) | `50` | -500 … 1500 |
| `V_kN` | V en +y (kN) | `30` | 0 … 300 |
| `M_kNm` | M alrededor de x (kN·m, como V·H) | `15` | -100 … 200 |
| `Bp_mm` | B placa en x (mm) | `400` | 200 … 800 |
| `Lp_mm` | L placa en y (mm) | `400` | 200 … 800 |
| `tp_mm` | Espesor (mm) | `20` | 8 … 60 |
| `fy_MPa` | fy (MPa) | `250` | 235 … 460 |
| `sold` | Tipo | `"filete"` | "filete" · "CJP" |
| `w_mm` | Pierna w (mm) | `6` | 3 … 16 |
| `Fexx_MPa` | F_EXX (MPa) | `480` | 410 … 700 |
| `e_anc_mm` | Borde de placa al anclaje (mm) | `50` | 30 … 150 |
| `d_anc_mm` | Diámetro (mm) | `16` | 12 · 16 · 20 · 24 · 30 |
| `hef_mm` | h_ef a la arandela (mm) | `150` | 80 … 300 |
| `dw_mm` | Arandela: diámetro (mm) | `40` | 20 … 120 |
| `tw_ar_mm` | Arandela: espesor (mm) | `6` | 3 … 30 |
| `futa_MPa` | f_uta (MPa) | `400` | 300 … 1000 |
| `fya_MPa` | f_ya (MPa) | `250` | 200 … 900 |
| `B_ped_mm` | Lado del pedestal (mm) | `600` | 400 … 1200 |
| `H_ped_mm` | Alto (mm) | `450` | 300 … 1000 |
| `fc_MPa` | f'c (MPa) | `25` | 17 … 50 |
| `pasos` | Incrementos máx | `60` | 5 … 300 |
| `dlam` | dλ por paso | `0.1` | 0.01 … 0.5 |
| `maxit` | Iteraciones máx / paso | `40` | 5 … 200 |
| `tol` | Tolerancia ‖ΔU‖ (m) | `1e-10` | 1e-08 · 1e-09 · 1e-10 · 1e-11 |
| `cortes` | Subdivisiones si no converge | `4` | 0 … 8 |
| `u_lim_mm` | Parar si u tapa > (mm) | `60` | 5 … 300 |

## `losa` — Losa (shell MITC4)

Cálculo: lineal.

| parámetro | qué es | por defecto | rango u opciones |
|---|---|---|---|
| `Lx` | Lado X (m) | `6` | 1 … 12 |
| `Ly` | Lado Y (m) | `4` | 1 … 12 |
| `t_cm` | Espesor (cm) | `20` | 8 … 60 |
| `apoyos` | Apoyos | `"simple"` | "simple" · "empotrada" · "dos_bordes" · "esquinas" |
| `E_MPa` | E (MPa) | `25000` | 10000 … 50000 |
| `nu` | ν | `0.2` | 0 … 0.45 |
| `q_D` | D superficial (kPa) | `2` | 0 … 20 |
| `q_L` | L superficial (kPa) | `3` | 0 … 20 |
| `P_L` | L puntual centro (kN) | `0` | 0 … 200 |
| `peso_propio` | Peso propio (en D) | `true` | true · false |
| `combo` | Combinación | `"D + L + E (servicio)"` | "D + L + E (servicio)" · "D" · "D + L" · "1.4 D" · "1.2 D + 1.6 L" · "1.2 D + 1.0 L + 1.0 E" · "0.9 D + 1.0 E" |
| `nx` | Elementos en X | `12` | 2 … 40 |
| `ny` | Elementos en Y | `8` | 2 … 40 |

## `solido` — Zapata / bloque sólido sobre suelo

Cálculo: lineal.

| parámetro | qué es | por defecto | rango u opciones |
|---|---|---|---|
| `B` | Ancho B en X (m) | `2` | 0.5 … 6 |
| `L` | Largo L en Y (m) | `2` | 0.5 … 6 |
| `H` | Altura H (m) | `0.6` | 0.2 … 2 |
| `col_cm` | Columna (cm) | `50` | 20 … 120 |
| `base` | Base (sin suelo) | `"empotrada"` | "empotrada" · "apoyada" |
| `suelo` | Modelar el suelo (sólidos) | `true` | true · false |
| `Es_MPa` | E suelo (MPa) | `30` | 2 … 500 |
| `nus` | ν suelo | `0.3` | 0 … 0.49 |
| `Ws` | Ancho del bloque de suelo (m) | `8` | 2 … 30 |
| `Hs` | Profundidad (m) | `5` | 1 … 20 |
| `nes` | Elementos fuera de la zapata (por lado) | `4` | 1 … 8 |
| `nzs` | Elementos en profundidad | `7` | 2 … 14 |
| `E_MPa` | E (MPa) | `25000` | 5000 … 50000 |
| `nu` | ν | `0.2` | 0 … 0.45 |
| `P_kN` | P columna (kN) | `800` | 0 … 5000 |
| `Hx_kN` | H en X (kN) | `0` | 0 … 1000 |
| `nx` | Elementos en X | `8` | 1 … 16 |
| `ny` | Elementos en Y | `8` | 1 … 16 |
| `nz` | Elementos en Z | `3` | 1 … 8 |

## `viga` — Viga a columna de hormigón: placa con anclajes

Cálculo: lineal y no lineal con daño.

| parámetro | qué es | por defecto | rango u opciones |
|---|---|---|---|
| `t_p_mm` | Espesor placa (mm) | `12` | 6 … 40 |
| `t_t_mm` | Espesor cartela (mm) | `10` | 6 … 30 |
| `fy_MPa` | fy (MPa) | `250` | 235 … 460 |
| `E_MPa` | E (MPa) | `200000` | 190000 … 210000 |
| `fc_MPa` | f'c (MPa) | `21` | 17 … 50 |
| `kc_MNm3` | k_c (MN/m³) | `60000` | 5000 … 200000 |
| `kN_kNm` | k_N anclaje (kN/m) | `50000` | 5000 … 200000 |
| `kV_kNm` | k_V anclaje (kN/m) | `15000` | 2000 … 100000 |
| `hef_mm` | h_ef (mm) | `100` | 60 … 300 |
| `anclaje` | Tipo de conexión | `"adhesivo"` | "adhesivo" · "arandela" · "quimico" |
| `d_w_mm` | Arandela embebida (perno nuevo): Ø (mm) | `40` | 20 … 100 |
| `t_w_mm` | Arandela embebida: espesor (mm) | `6` | 3 … 25 |
| `d_wp_mm` | Arandela de placa: Ø (mm) | `30` | 20 … 80 |
| `t_wp_mm` | Arandela de placa: espesor (mm) | `3` | 2 … 20 |
| `holgura_mm` | Agujero placa: holgura d₀ − d (mm) | `2` | 0.5 … 12 |
| `tau_cr` | τ fisurado (MPa) | `7` | 2 … 20 |
| `tau_uncr` | τ no fisurado (MPa) | `12` | 2 … 25 |
| `R_kN` | R de la viga, vertical (kN) | `40` | 0 … 120 |
| `capa` | Capa | `4` | 1 · 2 · 3 · 4 |
| `pasos` | Incrementos (pasos) | `300` | 10 … 1000 |
| `dlam_mm` | dδ por paso (mm) | `0.025` | 0.005 … 0.1 |
| `maxit` | Iteraciones máx / paso | `40` | 5 … 200 |
| `tol` | Tolerancia ‖ΔU‖ (m) | `1e-11` | 1e-06 · 1e-08 · 1e-09 · 1e-10 · 1e-11 |
| `cortes` | Subdivisiones si no converge | `4` | 0 … 8 |
| `parada` | Criterio de parada | `"R25"` | "R25" · "ep" · "ninguna" |
| `ep_lim` | Límite ε_p (%) | `5` | 0.5 … 20 |
| `contacto` | Contacto placa-hormigón | `"sin"` | "sin" · "coulomb" |
| `mu` | μ rozamiento (SUPUESTO, ACI 318-19 T. 22.9.4.2) | `0.7` | 0.2 … 1 |
| `viga` | Viga en el modelo | `"shells"` | "cartela" · "shells" |
| `L_v` | Largo de viga L_v (m, supuesto) | `0.3` | 0.15 … 1 |
| `kt_kn` | Kt / Kn (supuesto) | `1` | 1 · 0.1 · 0.01 |

## `soldadura` — Platina con 2 cordones de filete: daño dúctil hasta la rotura

Cálculo: no lineal.

| parámetro | qué es | por defecto | rango u opciones |
|---|---|---|---|
| `tp` | Espesor platina tp | `19.1` | 6 … 40 |
| `Hp` | Altura platina Hp | `30` | 15 … 80 |
| `tb` | Espesor placa tb | `19.1` | 6 … 40 |
| `B` | Ancho placa B | `63.5` | 30 … 120 |
| `cruciforme` | Cruciforme (simetría en y = −tb/2) | `true` | true · false |
| `wv` | Pierna en la platina wv | `7.2` | 3 … 16 |
| `wh` | Pierna en la placa wh | `5.1` | 3 … 16 |
| `af` | Camino raíz→cara medido (0 = sin penetración) | `7.6` | 0 … 14 |
| `n` | Divisiones por medio lado (malla) | `2` | 1 … 5 |
| `E_w` | E aporte | `185500` | 150000 … 220000 |
| `Fy_w` | Fy aporte (E70T-4: 354) | `354` | 250 … 600 |
| `Fu_w` | Fu aporte (E70T-4: 535) | `535` | 400 … 800 |
| `E_b` | E base | `195400` | 150000 … 220000 |
| `Fy_b` | Fy base | `392` | 235 … 500 |
| `Fu_b` | Fu base | `527` | 350 … 700 |
| `eu` | ε uniforme en Fu (SUPUESTO) | `0.12` | 0.05 … 0.25 |
| `epsD0` | ε_D en η = 1/3 (calibrado) | `0.06` | 0.01 … 0.5 |
| `cRT` | Forma exp(−c(η−1/3)), c (Rice-Tracey 1.5) | `1.5` | 0 … 3 |
| `uf` | u_f desplazamiento de falla (mm) | `0.05` | 0.005 … 0.3 |
| `visc` | Viscosidad η (regularización) | `0.002` | 0 … 0.02 |
| `delta` | δ máx en el tope (mm) | `1.3` | 0.2 … 3 |
| `ninc` | Incrementos | `130` | 20 … 400 |

## `nudo` — Nudo híbrido HA con perfil I pasante

Cálculo: no lineal.

| parámetro | qué es | por defecto | rango u opciones |
|---|---|---|---|
| `especimen` | Espécimen | `"E1"` | "E1" · "E2" · "E3" · "E4" · "E5" · "E6" · "E7" · "E8" · "E9" · "E10" |
| `luz` | Luz entre apoyos | `1700` | 800 … 3400 |
| `L_total` | Largo de la viga | `2100` | 1000 … 4000 |
| `b` | Ancho b | `250` | 150 … 400 |
| `h` | Peralte h | `400` | 250 … 700 |
| `ipe_h` | Perfil: altura hc | `140` | 80 … 300 |
| `ipe_bf` | Perfil: ancho de ala | `70` | 40 … 150 |
| `ipe_t` | Perfil: espesor ala y alma | `10` | 4 … 20 |
| `ipe_y0` | Perfil: borde inferior (desde el eje) | `-10` | -150 … 50 |
| `db` | Ø barras longitudinales | `16` | 10 … 25 |
| `de` | Ø estribos | `10` | 6 … 12 |
| `s_e` | Separación de estribos | `100` | 50 … 200 |
| `perfil` | Nudo (perfil pasante) | `1` | 1 · 0 |
| `susp` | Estribo suspensor Ø12 a 45° | `0` | 0 · 1 |
| `variante` | Datos del hormigón | `"anexo"` | "anexo" · "tesis" |
| `fc` | f'c | `34.5` | 15 … 60 |
| `E` | Ec | `25292.62` | 15000 … 40000 |
| `nu` | ν | `0.2` | 0.1 … 0.3 |
| `psi` | CDP: ángulo de dilatación ψ (°) | `36` | 15 … 45 |
| `K` | CDP: K | `0.667` | 0.5 … 1 |
| `fb0fc0` | CDP: fb0/fc0 | `1.16` | 1 … 1.3 |
| `mu` | CDP: viscosidad μ | `0.0001` | 0 … 0.001 |
| `ft_rel` | ft / f'c (supuesto: no publicado) | `0.1` | 0.03 … 0.15 |
| `fy_barra` | fy barras | `456.725` | 280 … 600 |
| `fy_perfil` | fy perfil (A588) | `352.4` | 235 … 460 |
| `fino` | Refinar malla (×) | `1` | 1 … 2 |
| `h_barra` | Tamaño de las T3D2 (mm) | `25` | 10 … 50 |
| `dmax` | Desplazamiento impuesto (mm) | `8` | 0.5 … 20 |
| `d0` | Incremento inicial (mm) | `0.02` | 0.005 … 0.2 |
| `dpaso` | Incremento máximo (mm) | `0.1` | 0.02 … 0.5 |
| `tol` | Tolerancia de equilibrio | `1e-06` | 1e-08 … 0.0001 |
| `maxit` | Iteraciones máx. | `60` | 10 … 100 |
| `newton` | Newton | `"completo"` | "completo" · "inicial" |
| `espejo` | Viga entera (espejo del ¼) | `true` | true · false |

## `viga_ha` — Viga de hormigón armado (Vecchio y Shim 2004), CDP con daño

Cálculo: no lineal.

| parámetro | qué es | por defecto | rango u opciones |
|---|---|---|---|
| `viga` | Viga | `"A1"` | "OA1" · "A1" · "B1" · "C1" |
| `hormigon` | Opacidad del hormigón | `0.35` | 0.1 … 1 |
| `campo_barras` | Barras y estribos (con el campo del hormigón) | `"σ Mises barras (MPa)"` | "σ Mises barras (MPa)" · "σ axial barras (MPa)" · "ε plástica barras (‰)" · "" |
| `espejo` | Viga entera (espejo del ¼) | `true` | true · false |
| `fc` | f'c | `22.6` | 15 … 60 |
| `Ec` | Ec | `36500` | 15000 … 45000 |
| `eps0` | ε0 (pico) | `0.0016` | 0.001 … 0.003 |
| `ft` | ft = 0.33√f'c (autores, p. 466) | `1.57` | 0.5 … 4 |
| `Gf` | Gf (N/mm, fib MC2010; supuesto) | `0.128` | 0.05 … 0.3 |
| `mu` | CDP: viscosidad μ | `0.0001` | 0 … 0.001 |
| `esh` | Acero: fin de la meseta εsh (supuesto) | `0.01` | 0.002 … 0.03 |
| `dx` | Tamaño en x (mm) | `50` | 25 … 100 |
| `ny` | Divisiones en h | `12` | 6 … 24 |
| `nz` | Divisiones en b/2 | `4` | 2 … 8 |
| `dmax` | Flecha impuesta (mm) | `25` | 2 … 50 |
| `d0` | Incremento inicial (mm) | `0.1` | 0.01 … 1 |
| `dpaso` | Incremento máximo (mm) | `0.5` | 0.05 … 2 |

## `nudo_ha` — Nudo viga-columna de hormigón armado

Cálculo: referencias precalculadas.

| parámetro | qué es | por defecto | rango u opciones |
|---|---|---|---|
| `caso` | Caso | `"NUDO1"` | "NUDO1" · "NUDO2" |
| `solo_armado` | Ver solo el ARMADO (ocultar hormigón) | `false` | true · false |
| `hormigon` | Opacidad del hormigón | `0.35` | 0.08 … 1 |
| `campo_barras` | Varillas y estribos (color) | `"σ Mises barras (MPa)"` | "σ Mises barras (MPa)" · "σ axial barras (MPa)" · "ε plástica barras (‰)" · "" |

## `cft` — Conexión viga I a columna tubular rellena (CFT) con diafragmas

Cálculo: no lineal monótono y modos.

| parámetro | qué es | por defecto | rango u opciones |
|---|---|---|---|
| `modelo` | Modelo | `"propio"` | "propio" · "v04" · "gallegos" |
| `caso` | Caso | `0` | 0 … 4 |
| `ver` | Ver | `"modo"` | "modo" · "partes" |
| `modo` | Modo n.º | `1` | 1 … 12 |
| `amp` | Amplitud (× tamaño) | `1` | 0.1 … 3 |
| `opac_relleno` | Relleno: opacidad (0 = oculto) | `1` | 0 … 1 |
| `B` | Columna: lado B | `350` | 200 … 600 |
| `t` | Columna: espesor t | `12` | 6 … 25 |
| `Hc` | Columna: alto | `3000` | 1200 … 4000 |
| `d` | Viga: peralte d | `430` | 200 … 700 |
| `bf` | Viga: ancho de ala bf | `170` | 100 … 300 |
| `tf` | Viga: espesor de ala tf | `12` | 6 … 30 |
| `tw` | Viga: espesor de alma tw | `12` | 5 … 20 |
| `Lb` | Viga: largo desde el diafragma | `1626` | 600 … 3000 |
| `td` | Diafragma: espesor td | `22` | 8 … 40 |
| `hd` | Diafragma: ancho hd desde la cara | `205` | 40 … 250 |
| `xs` | Rigidizador: distancia al diafragma | `300` | 100 … 1500 |
| `ts` | Rigidizador: espesor | `12` | 6 … 25 |
| `Fy_b` | Viga Fy | `387.2` | 235 … 500 |
| `Fu_b` | Viga Fu | `557.54` | 360 … 650 |
| `Ry` | Ry (AISC 341, Tabla A3.2) | `1.1` | 1 … 1.6 |
| `Fy_c` | Columna Fy | `387.2` | 235 … 500 |
| `Fy_d` | Diafragma Fy | `400.36` | 235 … 500 |
| `Fu_d` | Diafragma Fu | `555.41` | 360 … 650 |
| `fc` | Relleno f'c | `23.53` | 20 … 60 |

## `cftcol` — Columna CFT con pernos de corte (push-out)

Cálculo: no lineal.

| parámetro | qué es | por defecto | rango u opciones |
|---|---|---|---|
| `forma` | Tubo | `"cuadrado"` | "cuadrado" · "circular" |
| `B` | B lado / diámetro | `300` | 150 … 700 |
| `t` | t espesor del tubo | `8` | 4 … 25 |
| `nc` | Pernos por cara / en la vuelta | `2` | 1 … 8 |
| `nf` | Filas de pernos | `1` | 1 … 4 |
| `s` | Separación entre filas | `120` | 60 … 300 |
| `d` | d perno (vástago) | `16` | 10 … 25 |
| `hs` | h_s altura total del perno | `80` | 40 … 200 |
| `dh` | Ø de la cabeza | `25` | 15 … 45 |
| `k` | Espesor de la cabeza | `8` | 4 … 16 |
| `hw` | Collar de soldadura (alto) | `4` | 2 … 8 |
| `fc` | f'c relleno | `30` | 20 … 70 |
| `Fy_t` | Fy tubo | `350` | 235 … 500 |
| `Fu_t` | Fu tubo | `450` | 360 … 650 |
| `Fy_s` | Fy perno | `350` | 235 … 500 |
| `Fu_s` | Fu perno (AWS D1.1 tipo B: 450) | `450` | 400 … 600 |
| `Fu_w` | Fu soldadura del perno | `490` | 400 … 650 |
| `mu` | μ rozamiento acero-hormigón | `0.4` | 0 … 0.8 |
| `pared` | Tubo ↔ relleno | `"contacto"` | "contacto" · "sin" |
| `perno` | Perno ↔ relleno | `"contacto"` | "contacto" · "tie" |
| `carga` | Carga | `"nucleo"` | "nucleo" · "tubo" |
| `s_max` | Deslizamiento impuesto máx (mm) | `10` | 1 … 15 |
| `h` | Tamaño de elemento (mm) | `24` | 14 … 40 |
| `completo` | Columna completa (reflejar la franja) | `true` | true · false |
| `opac` | Relleno: opacidad (0 = oculto) | `1` | 0 … 1 |

## `rcs` — Nudo compuesto RCS cíclico (Le et al. 2020)

Cálculo: no lineal cíclico.

| parámetro | qué es | por defecto | rango u opciones |
|---|---|---|---|
| `hormigon` | Opacidad del hormigón | `0.25` | 0.05 … 1 |
| `campo_barras` | Barras y estribos | `"σ Mises barras (MPa)"` | "σ Mises barras (MPa)" · "σ axial barras (MPa)" · "ε plástica barras (‰)" · "" |
| `abaqus_campo` | Variable | `"σ Mises (MPa)"` | "σ Mises (MPa)" · "dt (daño a tracción)" · "dc (daño a compresión)" · "PEEQ acero" |
| `variante` | Aceros | `"abaqus"` | "abaqus" · "paper" |
| `N_kN` | Carga axial (kN) | `800` | 0 … 2000 |
| `mu` | CDP: viscosidad μ | `0.005` | 0 … 0.01 |
| `protocolo` | Carga | `"ciclico"` | "ciclico" · "monotono" |
| `t_hasta` | Cíclico hasta t (0.1 = 1 nivel; 3.2 = todo) | `0.4` | 0.1 … 3.2 |
| `dmax` | Monótono: δ máx (mm) | `60` | 5 … 120 |
| `dtmax` | Incremento máx. (tiempo) | `0.0125` | 0.002 … 0.025 |

## `varilla` — Arrancamiento de varilla corrugada

Cálculo: no lineal.

| parámetro | qué es | por defecto | rango u opciones |
|---|---|---|---|
| `tipo` | Tipo | `"corrugada"` | "corrugada" · "roscada" · "cabeza" · "lisa" |
| `db` | d_b (diámetro) | `24.7` | 8 … 40 |
| `h` | Altura de la corruga | `0.9485714285714285` | 0.3 … 3 |
| `c` | Separación de corrugas | `14` | 5 … 30 |
| `bH` | Forma: ancho en la cresta | `2.4` | 0.5 … 6 |
| `bF` | Forma: ancho en el pie | `4.4` | 0.5 … 10 |
| `p` | Paso de la rosca | `2` | 1 … 4 |
| `dh` | Diámetro de la cabeza | `32` | 12 … 80 |
| `k` | Espesor de la cabeza | `10` | 3 … 30 |
| `Lb` | Longitud adherente | `42` | 10 … 120 |
| `fcm` | f'c (MPa) | `30` | 15 … 80 |
| `fct` | f_ct tracción directa (MPa) | `2.799` | 1 … 6 |
| `fy` | fy acero (MPa) | `460` | 240 … 700 |
| `mu` | μ rozamiento acero-hormigón | `0.3` | 0.1 … 1 |
| `confin` | Hormigón | `"rigido"` | "rigido" · "libre" |
| `R` | Radio del bloque R (mm) | `50` | 25 … 100 |
| `h_z` | Tamaño en z junto a la corruga (mm) | `1.6` | 0.4 … 3 |
| `n_band` | Filas en la banda de la corruga | `2` | 1 … 4 |
| `s_max` | Deslizamiento impuesto s (mm) | `4` | 0.5 … 12 |
| `dmax` | Incremento máximo (mm) | `0.01` | 0.002 … 0.05 |
| `modo` | Cálculo | `"rapido"` | "rapido" |
| `completo` | Cilindro completo (reflejar la cuña 1/8) | `true` | true · false |
| `hormigon` | Mostrar el hormigón | `true` | true · false |

## `rbs` — Conexión sísmica RBS («hueso de perro») a columna cajón

Cálculo: no lineal monótono y cíclico.

| parámetro | qué es | por defecto | rango u opciones |
|---|---|---|---|
| `B` | B lado del cajón | `300` | 150 … 600 |
| `tcol` | t espesor de pared | `20` | 8 … 40 |
| `Lcol` | L altura de la columna | `3200` | 1500 … 5000 |
| `d` | d peralte | `330` | 200 … 700 |
| `bf` | bf ancho del ala | `240` | 120 … 400 |
| `tf` | tf espesor del ala | `15` | 8 … 40 |
| `tw` | tw espesor del alma | `8` | 5 … 25 |
| `Lbeam` | L viga (cara de columna → punta) | `2350` | 800 … 4000 |
| `a` | a (cara → inicio del corte) · 0.5–0.75 bf | `120` | 50 … 400 |
| `b` | b (largo del corte) · 0.65–0.85 d | `220` | 80 … 600 |
| `c` | c (profundidad del corte) · 0.1–0.25 bf | `40` | 10 … 120 |
| `tcp` | espesor del diafragma de continuidad | `25` | 8 … 40 |
| `ver_rig` | rigidizadores en la cara | `true` | true · false |
| `Fy_b` | Fy ala de la viga | `261` | 200 … 500 |
| `Fu_b` | Fu ala de la viga | `397` | 300 … 650 |
| `Fy_bw` | Fy alma de la viga | `269.5` | 200 … 500 |
| `Fu_bw` | Fu alma de la viga | `430.4` | 300 … 650 |
| `Ry` | Ry (sobre-resistencia; 1.0 si Fy es medido) | `1` | 1 … 1.5 |
| `delta_mm` | δ en la punta (mm) · θ = δ/L | `120` | 20 … 250 |
| `ninc` | incrementos | `50` | 10 … 120 |
| `dano` | daño dúctil + rotura en la RBS | `true` | true · false |
| `malla_h` | Tamaño de elemento aprox. (mm) | `40` | 25 … 80 |
| `proto` | Protocolo al recalcular | `"completo"` | "completo" · "corto" · "uno" |
| `imp` | Imperfección inicial en la RBS (mm) | `0.1` | 0 … 3 |
| `opac` | Columna: opacidad | `1` | 0.1 … 1 |
