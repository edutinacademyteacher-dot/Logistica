Material de práctica. La empresa, las personas y los datos son ficticios.
Comité simulado con Claude para practicar: estas decisiones no son de la empresa.

### (1) Presentación

**1. En el CEDI, los pedidos salen incompletos por faltantes en el picking, y esta es la causa con más puntos en el Pareto ponderado.**
- **Dato:** 25 novedades, 225 de 1.061 puntos (21,2 %). Todas atribuidas al CEDI, todas con el pedido a tiempo e incompleto, 12 en diciembre.
- **Acción:** en cada faltante en el picking, el CEDI anota si había producto al liberar el picking. Todo el año, empezando por diciembre. Por sí sola no baja los incompletos; con lo que se anote se decide la acción siguiente.

**2. En la última milla, los tenderos rechazan cajas por empaque dañado.**
- **Dato:** 15 novedades, 135 puntos (12,7 %). Todas atribuidas a última milla, todas con el pedido a tiempo e incompleto, en cinco barrios.
- **Acción:** revisar y anotar el empaque al recibir y antes de entregar, en todos los barrios, y reponer las cajas si se ve el daño al recibir. [Propuesta] Transporte participa en la revisión al recibir.

**3. En el CEDI, hay pedidos que no alcanzan el despacho del día y salen del CEDI entre uno y tres días después.**
- **Dato:** 42 de 322 novedades (13,0 %), 126 puntos (11,9 %). Salieron del CEDI 12 un día después, 11 dos días después y 19 tres días después.
- **Acción:** prioridad en el despacho siguiente ([Propuesta] el próximo que tenga espacio) y anotar por qué el pedido no alcanzó. Se espera que bajen los días de atraso, no el número de incumplimientos.

### (2) Objeción del gerente de CEDI, respuesta y resultado

**Objeción del gerente de CEDI**
- **Qué cuestiona:** que los 25 faltantes se atribuyan al CEDI. Para los incompletos, la regla asigna el pedido al eslabón donde se anotó la novedad. El texto «Faltante en el picking: salieron N cajas menos» dice dónde se detectó el faltante, no por qué ocurrió.
- **En qué se apoya:** «Faltó producto en el picking; se reprograma» suma otras 35 novedades. Entre las dos causas hay 60, de las que 13 son de importación, y en importación el producto pasa antes por aduana y zona franca. Además, 29 reprogramaciones se anotaron en el CEDI y quedaron «sin atribuir» (`novedades.csv`, `otif_atribuido_C2-1.csv`). El lugar donde se anota no prueba el origen.
- **Prueba que pide:** cuánto producto había en el CEDI al hacer el picking de cada uno de los 25, comparado con lo pedido.
- **¿Se puede sacar de los archivos?** No: no hay existencias ni producto por pedido.

**Respuesta de la presentadora o el presentador**
- Los 25 están en el CEDI porque ahí quedaron incompletos. El material no dice por qué faltó el producto, y por eso cambió el título.
- En los 25, ningún eslabón salió con más de una hora de atraso. En los tres de importación no hay novedad anotada en aduana ni en zona franca.
- Presentó diez pedidos elegidos por un programa entre los atribuidos al CEDI:

| Pedido | Recorrido y atraso (h) | Primer eslabón que falló | Novedad anotada |
|---|---|---|---|
| TA-999-001843 | CEDI 72,1 · aduana 72,1 · transporte 71,9 | CEDI | Faltó producto en el picking; se reprograma al 12/01. |
| TA-999-002140 | CEDI 29,7 · aduana 29,7 · transporte 29,6 | CEDI | El alistamiento terminó tarde. |
| TA-999-002504 | CEDI 23,9 · transporte 23,9 · última milla 23,9 | CEDI | Faltó producto en el picking; se reprograma al 12/02. |
| TA-999-004511 | CEDI 72,1 · aduana 72,0 · transporte 72,1 | CEDI | Se reprograma para el 11/05: no alcanzó el despacho del día. |
| TA-999-006638 | CEDI 0,0 · transporte 0,0 · última milla −0,2 | CEDI, por cantidad: 57 pedidas y 45 entregadas | Faltante en el picking: salieron 12 cajas menos. |
| TA-999-007057 | CEDI 47,9 · transporte 47,8 · última milla 47,8 | CEDI | Faltó producto en el picking; se reprograma al 02/09. |
| TA-999-007307 | aduana −0,2 · zona franca −0,2 · CEDI 71,9 · transporte 72,0 · última milla 71,8 | CEDI | Faltó producto en el picking; se reprograma al 02/09. |
| TA-999-008514 | aduana 0,0 · zona franca −0,2 · CEDI 48,0 · transporte 48,1 · última milla 48,1 | CEDI | Se reprograma para el 02/11: no alcanzó el despacho del día. |
| TA-999-008720 | CEDI 47,9 · aduana 47,8 · transporte 48,0 | CEDI | Se reprograma para el 02/11: no alcanzó el despacho del día. |
| TA-999-010293 | CEDI 6,4 · transporte 6,4 · última milla 6,7 | CEDI | Sin novedad |

La respuesta coincide con los archivos. Recalculé con código los diez recorridos con la regla de atribución, y el primer eslabón que falló coincide con la tabla y con `eslabon_de_origen` en los diez. También se confirma que en los 25 faltantes ningún eslabón pasó de 0,2 horas de atraso, y que la única novedad de los tres de importación está en el CEDI.

**Qué quedó probado**
- En estos diez, la atribución sigue la regla.
- En los nueve tarde, el CEDI es el primer eslabón con más de una hora de atraso, y los eslabones siguientes no suman más de 0,3 horas.
- En los dos de importación, aduana y zona franca salieron a tiempo.

**Qué no quedó probado**
- **Los otros 147 de los 157:** los diez son el 6,4 %.
- **Que la elección fuera al azar:** no se puede comprobar con los archivos.
- **Que la muestra represente a los 157:** hay 4 de exportación entre 10, frente a 33 entre 157. Hay solo 1 de los 25 faltantes, 1 de los 23 sin novedad y ninguno de los 2 de «Producto sin frío».
- **Por qué faltó producto ni quién fijó las fechas reprogramadas.**

**Posición final del gerente de CEDI**
- **Retira la objeción al título y a la atribución de los 25 al CEDI como eslabón:** el título nuevo dice lo mismo que el texto de las novedades.
- **Mantiene la objeción al porqué:** los archivos no dicen si faltó inventario o hubo un error de picking. Que no haya novedad en aduana ni en zona franca no prueba que el producto llegara completo al CEDI.

### (3) Decisiones del comité simulado

| Acción | Área que la haría | Decisión | Condición o razón |
|---|---|---|---|
| 1. En cada faltante en el picking, anotar si había producto al liberar el picking, todo el año empezando por diciembre | CEDI | **Aprobada con condición** | La primera versión, revisar la disponibilidad antes del picking, no se aprobó porque ningún dato mostraba que la disponibilidad fuera la causa. Dato de la versión corregida: las 25 novedades de faltante están anotadas en el CEDI (`novedades.csv`), 12 son de diciembre (`otif_atribuido_C2-1.csv`) y ninguna dice si había producto (`novedades_clasificadas_C2-2.csv`, columna `texto`). La acción mide lo que el dato no dice, en el mismo eslabón y momento, y no promete bajar los incompletos. Condición: definir con qué se comprueba que había producto al liberar el picking: [POR DEFINIR]. Sin esa definición, lo anotado no se puede comparar entre pedidos. |
| 2. Revisar y anotar el empaque al recibir y antes de entregar, en todos los barrios, con transporte en la revisión al recibir, y reponer cajas | Última milla | **Aprobada con condición** | Dato: 15 rechazos anotados en última milla, en cinco barrios, y los 15 pedidos pasaron por CEDI, transporte y última milla. El archivo no dice dónde se daña la caja, y anotar en los dos momentos lo muestra. Condición: de dónde sale el producto para reponer y quién lo lleva a la última milla: [POR DEFINIR]. |
| 3. Prioridad en el despacho siguiente que tenga espacio, y anotar por qué el pedido no alcanzó el despacho | CEDI | **Aprobada con condición** | Dato: 30 de los 42 pedidos salieron dos o tres días después, y la novedad no dice por qué. La salida del CEDI cae el día de la `fecha_reprogramada` en 35 pedidos y el día anterior en 7. En 25 de los 30, otro pedido de la muestra salió con transporte al mismo destino y del mismo flujo en un día intermedio. Ese conteo usa salidas de transporte planeadas o reales en `otif_atribuido_C2-1.csv`, y como la muestra no tiene todos los despachos, puede quedarse corto. Condiciones: quién fija la fecha reprogramada: [POR DEFINIR]. Si el despacho siguiente tiene espacio: [POR DEFINIR]. La acción baja los días de atraso, no el número de incumplimientos: los 12 pedidos que salieron al día siguiente siguen contando. |

### (4) Pendientes antes de empezar cada acción

**Acción 1**
- Con qué registro se comprueba que había producto al liberar el picking: [POR DEFINIR]. Responde: CEDI.
- [Propuesta] Dónde se anota: en la misma novedad del faltante, para que se pueda unir por `pedido` con los demás archivos. Responde: CEDI.

**Acción 2**
- De dónde sale el producto para reponer las cajas y quién lo lleva a la última milla. Responde: [POR DEFINIR].
- Cómo se hace la revisión al recibir entre transporte y última milla ([Propuesta]). Responden: transporte y última milla.

**Acción 3**
- Quién fija la fecha reprogramada. Responde: CEDI, porque anotó las 42 novedades. Si no es el CEDI, [POR DEFINIR].
- Si el despacho siguiente tiene espacio. Responde: [POR DEFINIR].
- El calendario real de despachos, para confirmar los «25 de 30». Responde: transporte.
