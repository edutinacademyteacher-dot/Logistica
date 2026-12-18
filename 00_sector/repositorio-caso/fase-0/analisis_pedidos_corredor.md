Material de práctica. La empresa, las personas y los datos son ficticios.

## (1) Punto de partida

**Filas leídas:** 2.730 de `otif_atribuido_C2-1.csv`, 322 de `novedades_clasificadas_C2-2.csv` y 19 de `pareto_C2-2.csv`. No cuento la línea de aviso, el encabezado ni la fila «Total».

**Para repetirlo en Excel:** importa los tres archivos con «;» como separador, empezando en la fila 2 (el encabezado). Así el encabezado queda en la fila 1 y los datos empiezan en la fila 2.

- **Meses:** son 9: enero, febrero, abril, mayo, julio, agosto, octubre, noviembre y diciembre. No hay marzo, junio ni septiembre.
- **Pedidos:** 2.730.
- **Incumplimientos:** 386, es decir, los pedidos con `cuenta_como_incumplimiento` en «sí».
- **OTIF:** 2.344 / 2.730 = **85,9 %**.

| Eslabón de origen | Incumplimientos | % de los 386 |
|---|---:|---:|
| CEDI | 157 | 40,7 % |
| sin atribuir | 82 | 21,2 % |
| transporte | 58 | 15,0 % |
| última milla | 50 | 13,0 % |
| aduana | 36 | 9,3 % |
| zona franca | 3 | 0,8 % |
| **Total** | **386** | **100 %** |

*Cómo repetir la tabla:* en `otif_atribuido_C2-1.csv` haz una tabla dinámica con `eslabon_de_origen` en filas y cuenta de `pedido` en valores, y filtra `cuenta_como_incumplimiento` = «sí».

*Cómo unir los dos archivos (lo usan las tres conclusiones):*
1. Pon los dos CSV como hojas del mismo libro, con los nombres «otif» y «novedades».
2. En la hoja «novedades», agrega una columna con `=BUSCARX(A2; otif!A:A; otif!AG:AG)` y cópiala hacia abajo. Trae `eslabon_de_origen`.
3. Para traer otras columnas, cambia `AG:AG` por:

| Columna que traes | Letra en «otif» |
|---|---|
| `mes` | B:B |
| `lugar_de_entrega` | L:L |
| `atraso_salida_h_cedi` | U:U |
| `a_tiempo` | AD:AD |
| `completo` | AE:AE |

## (2) Conclusiones

### 1. En el CEDI, los pedidos salen incompletos por falta de producto en el picking, y esta es la causa con más peso de gravedad

- **Qué se encontró:** «Faltante en el picking; sale incompleto» es la primera causa del Pareto ponderado. Las 25 novedades de esa causa están atribuidas al CEDI. En las 25 el pedido llegó a tiempo pero incompleto. 12 de las 25 son de diciembre.
- **Dato:** 225 puntos de 1.061, es decir, **21,2 % de los puntos** (25 novedades, nivel 3, peso 9).
- **De dónde sale:**
  - **Los 225 puntos y el 21,2 %:** en `pareto_C2-2.csv`, la fila con `causa` «Faltante en el picking; sale incompleto», columnas `novedades`, `puntos` y `porcentaje ponderado`. Los 1.061 puntos son el total de la columna `puntos`.
  - **Eslabón, a tiempo, completo y mes:** salen de la unión por `pedido` descrita en la sección 1, trayendo `eslabon_de_origen`, `a_tiempo`, `completo` y `mes`. Filtra `causa` = «Faltante en el picking; sale incompleto». Ves 25 filas, todas con CEDI, «sí» en a tiempo y «no» en completo, y 12 con diciembre.
- **Acción [Propuesta]:** antes de liberar el picking, el CEDI confirma que el producto de cada pedido está disponible, empezando por diciembre. Si falta producto, avisa antes de que el pedido salga incompleto.
- **Del dato a la acción:** el incumplimiento nace en el picking por producto que falta, así que el control se pone en ese mismo punto, antes de que el pedido salga.
- **Quién decide:** CEDI.

### 2. En la última milla, los tenderos rechazan cajas por empaque dañado

- **Qué se encontró:** es la segunda causa del Pareto ponderado. Las 15 novedades están atribuidas a la última milla, son de distribución a tenderos y en todas el pedido llegó a tiempo pero incompleto. 5 de las 15 son en Altamira Norte.
- **Dato:** 135 puntos de 1.061, es decir, **12,7 % de los puntos** (15 novedades, nivel 3, peso 9).
- **De dónde sale:**
  - **Los 135 puntos y el 12,7 %:** en `pareto_C2-2.csv`, la fila «Tendero rechaza cajas por empaque dañado», columnas `puntos` y `porcentaje ponderado`.
  - **Eslabón, completo y barrio:** salen de la unión por `pedido` de la sección 1, trayendo también `lugar_de_entrega`, y filtrando esa causa.
- **Acción [Propuesta]:** en los pedidos de tenderos, la última milla revisa y anota el estado del empaque en dos momentos: cuando recibe el pedido del eslabón anterior y antes de entregarlo. Se empieza por Altamira Norte. Si el daño se ve al recibir el pedido, las cajas se reponen antes de salir.
- **Del dato a la acción:** los pedidos llegan a tiempo pero el tendero rechaza cajas dañadas, y el archivo no dice dónde se dañan, así que anotar el empaque al recibir y al entregar muestra en qué tramo ocurre el daño y permite reponer las cajas antes de que el tendero las rechace.
- **Quién decide:** última milla.

### 3. En el CEDI, hay pedidos que no alcanzan el despacho del día y salen del CEDI entre uno y tres días después

- **Qué se encontró:** es la causa con más novedades en el Pareto contado y la tercera en el ponderado. Las 42 novedades están atribuidas al CEDI.
  - En todas el pedido llegó completo pero tarde, con `clase_reprogramacion` «causada por la operación».
  - Aparecen en los tres flujos (24 de distribución, 11 de importación y 7 de exportación) y en los 9 meses, con 7 como máximo en un mes.
  - Según `atraso_salida_h_cedi`, 12 pedidos salieron del CEDI un día después, 11 dos días después y 19 tres días después.
- **Dato:** 42 de 322 novedades, es decir, **13,0 % de las novedades** (126 de 1.061 puntos, 11,9 %). De esos 42 pedidos, 30 (71 %) salieron del CEDI dos o tres días después.
- **De dónde sale:**
  - **El 13,0 % y los 126 puntos:** en `pareto_C2-2.csv`, la fila «No alcanzó el despacho del día; pasa a otro día», columnas `novedades`, `porcentaje contado`, `puntos` y `porcentaje ponderado`.
  - **Eslabón, a tiempo, completo, flujo y mes:** salen de la unión por `pedido` de la sección 1, filtrando esa causa.
  - **Los días de atraso:** trae `atraso_salida_h_cedi` con la columna U:U. Valores de 23,8 a 24,1 horas son un día (12 pedidos); de 47,8 a 48,1 son dos días (11); de 71,8 a 72,1 son tres días (19). El 71 % sale de (11 + 19) / 42.
- **Acción [Propuesta]:** el pedido que no alcance el despacho del día entra con prioridad en el despacho siguiente. Además, el CEDI anota en la novedad por qué no alcanzó.
- **Del dato a la acción:** 30 de los 42 pedidos no salieron en el despacho siguiente sino dos o tres días después y la novedad no dice por qué, así que la acción los pone primero en el despacho siguiente y deja anotado el motivo.
- **Quién decide:** CEDI.

## (3) Por qué ese orden

Ordené por el **Pareto ponderado**: 21,2 %, 12,7 % y 11,9 %, que juntos suman el 45,8 % de los puntos. La cuarta fila, «Reprogramación sin causa en el texto», tiene 123 puntos, apenas 3 menos que la conclusión 3.

## (4) Preguntas para el comité de operaciones

- **C1 (conclusión 1):** ¿El faltante viene de producto que no hay en el inventario del CEDI o de errores al hacer el picking? ¿Qué cambia en diciembre, que concentra 12 de los 25 casos? El archivo no lo dice.
- **C2 (conclusión 2):** ¿Hay producto disponible para reponer las cajas dañadas antes de que el pedido salga hacia el tendero, y quién lo entrega a la última milla? [POR DEFINIR]
- **C3 (conclusión 3):** ¿Por qué no alcanzaron el despacho del día esos pedidos? La falta de capacidad es una posibilidad, pero el texto no la nombra. ¿Tiene el despacho siguiente espacio para darles prioridad? [POR DEFINIR]

## Dudas

- **Incumplimientos sin novedad:** 64 de los 386 incumplimientos no tienen novedad, 41 sin atribuir y 23 del CEDI. El Pareto, y por tanto las conclusiones, cubre solo 322. Los 23 casos del CEDI se le preguntan al CEDI. Para los 41 sin atribuir, el área es [POR DEFINIR].
- **Incumplimientos sin atribuir:** son 82, todos con `clase_reprogramacion` «sin evidencia». Ningún eslabón responde por ellos en los archivos, así que no saqué conclusión sobre ellos. A qué área preguntarle es [POR DEFINIR].
- **Producto sin frío:** tiene 4 novedades y 108 puntos (10,2 %), pero está atribuido a tres eslabones distintos: CEDI 2, aduana 1 y transporte 1. No lo propuse como conclusión porque no tiene una sola área que decida. Habría que preguntarles a esas tres áreas.
- **Registrador con calibración vencida:** la causa «Registrador de temperatura con calibración vencida» tiene nivel y peso en [POR DEFINIR]. La dejé así, por lo que no suma en los 1.061 puntos. Si se le asigna un peso, los porcentajes ponderados cambian. El texto de la novedad nombra a calidad; habría que preguntarle a esa área.
- **Tamaño de la muestra:** diciembre trae 330 pedidos y 63 incumplimientos, frente a 300 pedidos y 36 a 41 incumplimientos en cada uno de los otros meses. Faltan marzo, junio y septiembre. Los archivos no explican por qué. A quién preguntarle es [POR DEFINIR]; [Propuesta] preguntarle a quien preparó la muestra.
