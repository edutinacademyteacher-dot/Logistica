# Registro de cambios · Logística

| Campo | Valor |
| --- | --- |
| Sector | Logística |
| Etapa | A1 · Auditoría de coherencia |
| Fecha de cierre del registro | 2026-10-21 |
| Fuente de cada cambio | `AUDITORIA-COHERENCIA-Logística.md`, versión de cierre (hallazgos H1 a H35 y HR1 a HR16) |
| Cómo se comprobó | Cada archivo final se comparó con su original: el original contiene cada frase «Antes», el final contiene cada frase «Después», y al aplicar solo esas sustituciones al original se obtiene exactamente el archivo final |

Las empresas y los datos del caso son ficticios.

## 1. Resumen por archivo

| Archivo | Cambios | Hallazgos | Estado |
| --- | --- | --- | --- |
| `02_caso_referencia.md` | 7 | H1, H2, H3, H4, H23, H29, H34 | Versión final en el Proyecto |
| `01_principios.md` | 8 | H11, H12, H13, H14, H24, H27, H28, H34 | Versión final en el Proyecto |
| `03_rutas_por_rol.md` | 7 | H11, H12, H13, H14, H18, H27 | Versión final en el Proyecto |
| `LOG-TRC-03.md` | 4 | H7, H19 | Versión final en el Proyecto |
| `LOG-DIR-01.md` | 3 | H6, H17 | Versión final en el Proyecto |
| `LOG-DIR-02.md` | 3 | H17, H18 | Versión final en el Proyecto |
| `LOG-DIR-04.md` | 3 | H31, H35 | Versión final en el Proyecto |
| `LOG-TIC-02.md` | 5 | H5 | Versión final en el Proyecto |
| `LOG-TIC-03.md` | 3 | H9, H33 | Versión final en el Proyecto |
| `LOG-TCT-01.md` | 1 | H10 | Versión final en el Proyecto |
| `LOG-UMI-02.md` | 1 | H26 | Versión final en el Proyecto |
| `LOG-UMI-03.md` | 1 | H21 | Versión final en el Proyecto |
| `LOG-HSQ-01.md` | 1 | H20 | Versión final en el Proyecto |
| `LOG-ADM-03.md` | 2 | H8 | Versión final en el Proyecto |
| `LOG-COM-01.md` | 1 | H30 | Versión final en el Proyecto |
| `LOG-CAR-02.md` | 1 | H32 | Versión final en el Proyecto |

## 2. Cambios en detalle

### `02_caso_referencia.md`

| Hallazgo | Dónde | Antes | Después |
| --- | --- | --- | --- |
| H34 | Tabla de componentes, fila «Aduana ágil» | «Expedientes completos y clasificación arancelaria asistida, con decisión del declarante» | «Expedientes completos para la firma del declarante y clasificación arancelaria asistida, con decisión del especialista» |
| H4 | Tabla de fases, fila 1 | «Hoja de ruta, caso de negocio, gobierno de datos de clientes y plan de cambio \| DIR-01 a DIR-03, ADM-03» | «Hoja de ruta, caso de negocio y gobierno de datos de clientes \| DIR-01 a DIR-03» |
| H3 | Tabla de fases, fila 2 | «Seguridad, integración con Cordillera y Andina, MCP y modelo de datos \| TIC-01 a TIC-04» | «Seguridad, integración con Cordillera y Andina y MCP \| TIC-01, TIC-02, TIC-04» |
| H1, H2 y H29 | Tabla de fases, fila 3 | «3. Torre de control \| 8 semanas \| Visibilidad del corredor, protocolo de excepciones y OTIF \| TCT-01 a TCT-03» | «3. Torre de control y conductor conectado \| 8 semanas \| Aplicación del conductor, visibilidad del corredor y protocolo de excepciones \| TRA-04, TCT-01, TCT-02» |
| H1, H2, H3 y H29 | Tabla de fases, fila 5 | «5. CEDI, transporte y última milla \| 16 semanas \| Slotting, picking, inventario, asistente de bodega, rutas, flota, predictivo, conductor, ruteo, prueba de entrega y devoluciones \| CED-01 a CED-04, TRA-01 a TRA-04, UMI-01 a UMI-03» | «5. CEDI, transporte, última milla y nivel de servicio \| 16 semanas \| Slotting, picking, inventario, asistente de bodega, rutas, flota, predictivo, ruteo, prueba de entrega, devoluciones, OTIF y modelo de datos \| CED-01 a CED-04, TRA-01 a TRA-03, UMI-01 a UMI-03, TCT-03, TIC-03» |
| H4 | Tabla de fases, fila 7 | «cuentas clave, formación y nuevos servicios \| ADM-01, ADM-02, ADM-04, COM-01, COM-02, COM-04, DIR-04» | «cuentas clave, formación, plan de cambio y nuevos servicios \| ADM-01 a ADM-04, COM-01, COM-02, COM-04, DIR-04» |
| H23 | «El expediente de referencia» | «cada entregable que produce un curso es el insumo del siguiente en la ruta.» | «cada entregable que produce un curso queda como insumo de los cursos que lo usan después.» |

### `01_principios.md`

| Hallazgo | Dónde | Antes | Después |
| --- | --- | --- | --- |
| H28 | P6 | «como el especialista en clasificación arancelaria y el declarante; aquí aparecen por separado» | «como el especialista en clasificación arancelaria y el auxiliar de aduanas; aquí el especialista y el declarante aparecen por separado» |
| H34 | Tabla de componentes, fila «Aduana ágil» | «Expedientes completos y clasificación arancelaria asistida, con decisión del declarante» | «Expedientes completos para la firma del declarante y clasificación arancelaria asistida, con decisión del especialista» |
| H24 | Diagrama del caso | `E --> F[Nuevos servicios<br/>y clientes]` | `E --> F[Negocio<br/>y escala]` · `C --> G[Carga, HSEQ y servicio<br/>desde el mes 5]` |
| H27 | Tabla de rutas, director de aduanas | «ADU-04 → ADU-01 → ADU-02» | «ADU-01 → ADU-02 → ADU-04» |
| H14 | Tabla de rutas, gerente de carga internacional | «CAR-01 → CAR-02 → CAR-03» | «CAR-03 → CAR-01 → CAR-02» |
| H11 | Tabla de rutas, gestión humana y formación | «ADM-03 → ADM-04» | «ADM-04 → ADM-03» |
| H12 | Tabla de rutas, arquitecto | «TIC-04 → TIC-01 → TIC-02» | «TIC-01 → TIC-04 → TIC-02» |
| H13 | Tabla de rutas, analista de datos | «TIC-03 → TCT-03» | «TCT-03 → TIC-03» |

### `03_rutas_por_rol.md`

| Hallazgo | Dónde | Antes | Después |
| --- | --- | --- | --- |
| H18 | Ruta del gerente general, fase 2 | «Caso del piloto para la junta.» | «Caso del piloto para el comité financiero.» |
| H27 | Ruta del director de aduanas | «Fase 1 · ADU-04 … · Fase 2 · ADU-01 … · Fase 3 · ADU-02 …» | «Fase 1 · ADU-01 … · Fase 2 · ADU-02 … · Fase 3 · ADU-04 …» |
| H14 | Ruta del gerente de carga internacional | «Fase 1 · CAR-01 … · Fase 2 · CAR-02 … · Fase 3 · CAR-03 …» | «Fase 1 · CAR-03 … · Fase 2 · CAR-01 … · Fase 3 · CAR-02 …» |
| H11 | Ruta de gestión humana y formación | «Fase 1 · ADM-03 … · Fase 2 · ADM-04 …» | «Fase 1 · ADM-04 … · Fase 2 · ADM-03 …» |
| H12 | Ruta del arquitecto | «Fase 1 · TIC-04 … · Fase 2 · TIC-01 …» | «Fase 1 · TIC-01 … · Fase 2 · TIC-04 …» |
| H13 | Ruta del analista de datos | «Fase 1 · TIC-03 … · Fase 2 · TCT-03 …» | «Fase 1 · TCT-03 … · Fase 2 · TIC-03 …» |
| H13 | Ruta del analista de datos, proyecto ampliado | «Une en un solo modelo los datos de almacén, transporte, aduana y facturación, y construye sobre él el tablero OTIF por cliente.» | «Construye el tablero OTIF por cliente y une en un solo modelo los datos de almacén, transporte, aduana y facturación con esas definiciones.» |

En las rutas reordenadas, cada curso conserva su línea completa; solo cambian su número de fase y su posición.

### `LOG-TRC-03.md`

| Hallazgo | Dónde | Antes | Después |
| --- | --- | --- | --- |
| H19 | Diseño instruccional | «en 6 clases de 2 horas, con coordinadores de CEDI» | «en 6 clases de 2 horas, que operarios, conductores y auxiliares toman en el celular en bloques cortos, con coordinadores de CEDI» |
| H7 | Diseño instruccional | «El profesor trabaja con cinco clientes de TransAndes» | «El profesor trabaja con cuatro clientes de TransAndes» |
| H7 | Unidad 3 | «El proyecto se completa con la matriz de cinco clientes publicada.» | «El proyecto se completa con la matriz de cuatro clientes publicada.» |
| H7 | Clase 3.2, procedimiento | «El profesor presenta la matriz de cinco clientes» | «El profesor presenta la matriz de cuatro clientes» |

### `LOG-DIR-01.md`

| Hallazgo | Dónde | Antes | Después |
| --- | --- | --- | --- |
| H6 | Resultado | «una hoja de ruta que empieza por la visibilidad del corredor y la aduana» | «una hoja de ruta que empieza por los datos y las integraciones que necesitan la visibilidad del corredor y la aduana» |
| H17 | Contexto | «más de la mitad de los 400 camiones son de terceros sin integración» | «buena parte de los 400 camiones son de terceros sin integración» |
| H17 | Clase 1.1 | «más de la mitad de los camiones son de terceros sin integración» | «buena parte de los camiones son de terceros sin integración» |

### `LOG-DIR-02.md`

| Hallazgo | Dónde | Antes | Después |
| --- | --- | --- | --- |
| H17 | Contexto | «la mitad de la flota son terceros a los que se paga por viaje» | «buena parte de la flota son terceros a los que se paga por viaje» |
| H18 | Objetivo general | «defiende el caso ante la junta» | «defiende el caso ante el comité financiero» |
| H18 | Clase 3.2, lectura | «**Presentar a la junta.**» | «**Presentar al comité financiero.**» |

### `LOG-DIR-04.md`

| Hallazgo | Dónde | Antes | Después |
| --- | --- | --- | --- |
| H31 | Contexto | «y un sistema de calidad.» | «y un sistema de calidad. TransAndes ya guarda medicamentos de Vitalia en un área habilitada, pero esa área no alcanza para el servicio nuevo.» |
| H35 | Clase 4.1, lectura | «piloto con un cliente» | «prueba con un cliente» |
| H35 | Clase 4.1, procedimiento | «antes del piloto con una línea de Vitalia» | «antes de la prueba con una línea de Vitalia» |

### `LOG-TIC-02.md`

| Hallazgo | Dónde | Antes | Después |
| --- | --- | --- | --- |
| H5 | Proyecto ampliado | «Lo usan la torre de control y el asistente de servicio.» | «Lo usan la torre de control y lo usará el asistente de servicio.» |
| H5 | Resultado | «La torre de control y el asistente consultan en segundos lo que necesitan, y» | «La torre de control consulta en segundos lo que necesita, el servidor queda listo para el asistente de servicio, y» |
| H5 | Contexto | «TCT-01 y COM-03 necesitan consultar» | «TCT-01 y COM-03 van a necesitar consultar» |
| H5 | Clase 3.1, lectura | «cómo el asistente de COM-03 recibe» | «cómo el asistente de COM-03 recibirá» |
| H5 | Clase 3.1, procedimiento | «que conectó el asistente de servicio con una cuenta con acceso a todos los clientes; cada sesión del asistente queda limitada al titular que se verificó» | «que conectó la cuenta prevista para el asistente de servicio con acceso a todos los clientes; cada sesión del asistente quedará limitada al titular que se verifique» |

### `LOG-TIC-03.md`

| Hallazgo | Dónde | Antes | Después |
| --- | --- | --- | --- |
| H9 | Contexto | «Cada área de TransAndes tiene su hoja con su versión de los datos, y el informe mensual» | «Fuera del reporte semanal y del tablero de OTIF, cada área de TransAndes mantiene su hoja con su versión de los datos, y el informe mensual» |
| H33 | Contexto | «así que no se puede saber cuánto tardó en cada eslabón.» | «así que cada análisis reconstruye por su cuenta cuánto tardó cada pedido en cada eslabón.» |
| H33 | Clase 1.2, procedimiento | «con eso se miden los tiempos por eslabón que usa TCT-03» | «con eso se miden en un solo lugar los tiempos por eslabón que TRC-04 y TCT-03 calculaban por separado» |

### `LOG-TCT-01.md`

| Hallazgo | Dónde | Antes | Después |
| --- | --- | --- | --- |
| H10 | Clase 3.1, procedimiento | «el analista decide la acción y la comunicación con el protocolo de TCT-02» | «el analista decide la acción y la comunicación al cliente, que seguirá el protocolo de TCT-02» |

### `LOG-UMI-02.md`

| Hallazgo | Dónde | Antes | Después |
| --- | --- | --- | --- |
| H26 | Clase 2.1, lectura | «abrir la devolución de UMI-03» | «abrir la devolución» |

### `LOG-UMI-03.md`

| Hallazgo | Dónde | Antes | Después |
| --- | --- | --- | --- |
| H21 | Diseño instruccional | «en 4 clases de 2 horas, con jefes de bodega» | «en 4 clases de 2 horas, que los auxiliares toman en el celular en bloques cortos, con jefes de bodega» |

### `LOG-HSQ-01.md`

| Hallazgo | Dónde | Antes | Después |
| --- | --- | --- | --- |
| H20 | Diseño instruccional | «en 6 clases de 2 horas, con HSEQ» | «en 6 clases de 2 horas, que los conductores toman en el celular en bloques cortos, con HSEQ» |

### `LOG-ADM-03.md`

| Hallazgo | Dónde | Antes | Después |
| --- | --- | --- | --- |
| H8 | Contexto | «Los operarios y conductores ven llegar la telemetría» | «Los operarios y conductores ya trabajan con la telemetría» |
| H8 | Clase 1.1, procedimiento | «que usarán la aplicación de TRA-04 sin ser empleados» | «que usan la aplicación de TRA-04 sin ser empleados» |

### `LOG-COM-01.md`

| Hallazgo | Dónde | Antes | Después |
| --- | --- | --- | --- |
| H30 | Clase 2.2, procedimiento | «TransAndes demuestra hoy entre 86% y 94%, y la oferta compromete 95% desde el cuarto mes con un plan de arranque» | «la oferta compromete el OTIF que TCT-03 demuestra para la operación, con un plan de arranque» |

### `LOG-CAR-02.md`

| Hallazgo | Dónde | Antes | Después |
| --- | --- | --- | --- |
| H32 | Herramientas y métodos, MCP | «el servidor de TIC-02 consulta los hitos que llegan de las integraciones con las navieras» | «el servidor de TIC-02 consulta en el TMS los hitos que llegan de las integraciones con las navieras aprobadas en TCT-01» |

## 3. Hallazgos que no cambiaron ningún texto

| Hallazgo | Por qué | Fuente |
| --- | --- | --- |
| H15 | Rechazado: las olas no fijan el momento de la historia | Glosario, secciones 2 y 7.2 · HR9 · DD-1 |
| H16 | Rechazado: una duración del relato no limita la línea de tiempo | Regla R2 · HR9 · DD-1 |
| H22 | Rechazado: el tronco común es suministro, no obligación | Regla R1 · HR9 · DD-1 |
| H25 | Sin cambio de texto: la Biblia registra la junta directiva, el comité financiero y el comité comercial | DD-5 |
| HR16 | La propia revisión indica que no cambia nada | `REVISION-2-AUDITORIA-COHERENCIA-Logística.md` |

## 4. Fichas sin cambios

Las otras 35 fichas no tienen correcciones: LOG-TRC-01, LOG-TRC-02, LOG-TRC-04, LOG-TRC-05, LOG-DIR-03, LOG-TIC-01, LOG-TIC-04, LOG-TRA-01, LOG-TRA-02, LOG-TRA-03, LOG-TRA-04, LOG-TCT-02, LOG-TCT-03, LOG-ADU-01, LOG-ADU-02, LOG-ADU-03, LOG-ADU-04, LOG-ZFR-01, LOG-ZFR-02, LOG-ZFR-03, LOG-CED-01, LOG-CED-02, LOG-CED-03, LOG-CED-04, LOG-UMI-01, LOG-CAR-01, LOG-CAR-03, LOG-HSQ-02, LOG-HSQ-03, LOG-COM-02, LOG-COM-03, LOG-COM-04, LOG-ADM-01, LOG-ADM-02 y LOG-ADM-04.

Cuatro de ellas cambian de fase en la tabla de `02` (TRA-04, TCT-03, TIC-03 y ADM-03), pero su texto no cambia.

## 5. Documentos nuevos

| Archivo | Qué es | Versiones |
| --- | --- | --- |
| `AUDITORIA-COHERENCIA-Logística.md` | Auditoría de coherencia del sector | Entrega inicial con H1 a H29 · revisión 1 (HR1 a HR11, H30 a H35) · revisión 2 (HR12 a HR16) · versión de cierre con el estado final de cada hallazgo y la sección «Para la Biblia» |
| `REVISION-AUDITORIA-COHERENCIA-Logística.md` | Primera revisión de AUDITOR (2026-10-21) | Entrada; no se modifica |
| `REVISION-2-AUDITORIA-COHERENCIA-Logística.md` | Segunda revisión de AUDITOR (2026-10-21) | Entrada; no se modifica |
| `ORIGINAL-…md` | Texto anterior a la auditoría de `01`, `02`, `03` y de once fichas, para la comparación de AUDITOR | No van al Proyecto PROD ni al LAB |
| `repositorio-caso/fase-0/politica_uso_ia_transandes_v1-0.md` | Política de uso de IA de TransAndes, versión 1.0: entregable de la fase 0 de TRC-01, copia idéntica de lo que entregó el laboratorio de LOG-TRC-01 (REG-LOGTRC01-C2.2-05). La Biblia la cita en 4.2 | 1.0 (2026-11-12, sección 9.2). Una versión nueva entra con otro nombre, sin borrar esta |
| `repositorio-caso/fase-0/matriz_requisitos_Andina.md` | Matriz de requisitos de Distribuidora Andina, versión 1.0: entregable de la fase 0 de TRC-03, copia idéntica de lo que entregó el laboratorio de LOG-TRC-03 (REG-LOGTRC03-C2.1-05), aprobada en la fase 0 (REG-LOGTRC03-C3.2-16 a -18). La Biblia la cita en 4.2 | 1.0 (2026-11-24, sección 9.14). Una versión nueva entra con otro nombre, sin borrar esta |
| `repositorio-caso/fase-0/matriz_requisitos_Vitalia.md` | Matriz de requisitos de Vitalia, versión 1.0: entregable de la fase 0 de TRC-03, copia idéntica de lo que entregó el laboratorio de LOG-TRC-03 (REG-LOGTRC03-C2.2-05), aprobada en la fase 0 (REG-LOGTRC03-C3.2-16 a -18). La Biblia la cita en 4.2 | 1.0 (2026-11-24, sección 9.14). Una versión nueva entra con otro nombre, sin borrar esta |
| `repositorio-caso/fase-0/matriz_requisitos_Cordillera.md` | Matriz de requisitos de Alimentos Cordillera, versión 1.0: entregable de la fase 0 de TRC-03, copia idéntica de lo que entregó el laboratorio de LOG-TRC-03 (REG-LOGTRC03-C3.2-05), aprobada en la fase 0 (REG-LOGTRC03-C3.2-16 a -18). La Biblia la cita en 4.2 | 1.0 (2026-11-24, sección 9.14). Una versión nueva entra con otro nombre, sin borrar esta |
| `repositorio-caso/fase-0/matriz_requisitos_Altiplano.md` | Matriz de requisitos de Altiplano Sur, versión 1.0: entregable de la fase 0 de TRC-03, copia idéntica de lo que entregó el laboratorio de LOG-TRC-03 (REG-LOGTRC03-C3.2-11), aprobada en la fase 0 (REG-LOGTRC03-C3.2-16 a -18). La Biblia la cita en 4.2 | 1.0 (2026-11-24, sección 9.14). Una versión nueva entra con otro nombre, sin borrar esta |
| `repositorio-caso/fase-0/registro_aprobacion_matrices.md` | Registro de la aprobación de las cuatro matrices de requisitos en la fase 0: copia idéntica de lo que entregó el laboratorio de LOG-TRC-03 (REG-LOGTRC03-C3.2-16 a -18). La Biblia lo cita en 4.2 | Sin versión: no tiene código, versión ni dueño dentro del control de documentos (Biblia 4.2, nota). Copiado el 2026-11-24 (sección 9.14) |
| `repositorio-caso/fase-0/matriz_riesgos_seguridad_corredor_v1-0.md` | Matriz de riesgos de seguridad del corredor, versión 1.0: entregable de la fase 0 de TRC-05, copia idéntica de lo que entregó el laboratorio de LOG-TRC-05 (REG-LOGTRC05-C3.2-05), aprobada sin cambios por el coordinador HSEQ (REG-LOGTRC05-C3.2-04). La Biblia la cita en 4.2 | 1.0 (2026-12-10, sección 9.18). Una versión nueva entra con otro nombre, sin borrar esta |
| `repositorio-caso/fase-0/analisis_pedidos_corredor.md` | Conclusiones del análisis de pedidos, tiempos y novedades del corredor: entregable de la fase 0 de TRC-04, copia idéntica de lo que entregó el laboratorio de LOG-TRC-04 (REG-LOGTRC04-C3.1-05). La Biblia las cita en 4.2 | Sin versión: no tiene aprobación en el caso (LOG-TRC-04: P-E2-859). Copiado el 2026-12-18 (sección 9.24) |
| `repositorio-caso/fase-0/registro_aprobacion_acciones_corredor.md` | Registro del comité simulado de la clase 3.2 de TRC-04, que presenta las tres conclusiones y decide sus acciones: copia idéntica de lo que entregó el laboratorio de LOG-TRC-04 (REG-LOGTRC04-C3.2-06). Material del ejercicio, no decisiones de TransAndes (LOG-TRC-04: P-E2-726 y P-E2-813). La Biblia lo cita en 4.2 | Sin versión: material del ejercicio. Copiado el 2026-12-18 (sección 9.24) |
| `13_errores_conocidos_Logística.md` | Errores conocidos del sector, con el formato de `kit/13_errores_conocidos.md`: 24 filas de LOG-TRC-01 (los 22 candidatos de `LOG-TRC-01/RETRO.md`, sección 7, uno de la sección 5 y el de las horas por etapa que no se registraron, que pidió la responsable al cerrar). Memoria del sector: no se envió al equipo del kit, por decisión de la responsable. Va en el conocimiento de PROD · Logística · Preparación y de AUDITOR · Logística | 1 (2026-11-12, LOG-TRC-01, P-E6-23) · 2 (2026-11-24, LOG-TRC-03: filas 25 a 27, de su retro aprobada; ficha de producción de LOG-TRC-03, fila 243) · 3 (2026-11-25, LOG-TRC-05: fila 28, del descarte de la primera ejecución de C1.1B, aprobada por la responsable; `U1_nota_ajustes.md` de LOG-TRC-05, sección 3) · 4 (2026-11-27, LOG-TRC-05: filas 29 a 36, de las notas de ajustes aprobadas de la U1 (29 a 31), la U2 (32 y 33) y la U3 (34 a 36), sección 5; aplicadas con el permiso de la responsable, ficha de producción de LOG-TRC-05, P-E2-75) · 5 (2026-12-10, LOG-TRC-05: fila 37, de su retro, y la columna «Etapa» en la solución de la fila 11, aprobadas por la responsable y por dirección pedagógica, Amparo, según información de la responsable; aplicadas con su permiso, ficha de producción de LOG-TRC-05, P-E2-245 y P-E2-251). Cada curso del sector agrega aquí lo que aprende en su retro, con una fila por error |

## 6. Archivos que salieron del Proyecto

| Archivo | Qué pasó |
| --- | --- |
| `04_fichas_cursos.md` | Ya no está en el Proyecto: sus fichas están separadas en los 48 archivos `LOG-…md`. No consta quién lo retiró ni cuándo |
| `LOG-TRA-03(1).md` | Duplicado idéntico de `LOG-TRA-03.md`. Lo borró el responsable (HR15) |

## 7. Lo que no consta

- **Originales de `01`, `02` y `03`.** Se reconstruyeron deshaciendo las correcciones sobre la versión final. La reconstrucción es exacta: cada frase corregida aparece una sola vez, al volver a corregirla se obtiene el archivo final, y conserva el número de líneas del original (282, 121 y 492).
- **Originales de COM-01 y CAR-02.** No se guardaron. Para este registro se obtuvieron deshaciendo H30 y H32 sobre la versión final.
- **Las 35 fichas sin cambios.** No se pudieron comparar con `04_fichas_cursos.md`, porque ese archivo ya no está en el Proyecto.

## 8. Pendientes para otros cursos

| N.º | Para | Pendiente | Origen | Estado |
| --- | --- | --- | --- | --- |
| RC-P1 | Etapa 0 de LOG-TRC-05 (matriz de riesgos de seguridad del corredor) | Si la matriz de riesgos necesita la empresa de seguridad o el acompañamiento de seguridad de los viajes de Altiplano Sur, entran a la Biblia por este registro de cambios, tomando lo que dice el material de LOG-TRC-01 (`lote_6_tipos_transporte_y_despacho.md`, solicitud de acompañamiento de seguridad). Hoy son material del curso LOG-TRC-01 y no están en la Biblia | Integradora del sector, 2026-11-09 (LOG-TRC-01, P-E5-17 y P-E5-18) | Cerrado por la entrada de LOG-TRC-05 (sección 9.3) |
| RC-P2 | LOG-CED-01, LOG-CED-04, LOG-TRA-01 y LOG-UMI-03 | Sus fichas usan «la matriz de requisitos de TRC-03» (LOG-CED-04: «construido como skill sobre la matriz de requisitos de TRC-03»). TRC-03 entrega cuatro matrices, una por cliente y cada una en el espacio de su cliente, y una skill de método sin datos de clientes (Biblia 4.2). Las copias de `repositorio-caso/fase-0/` llevan las marcas «Propuesta» y «POR DEFINIR» del laboratorio: se leen como dice «Cómo leer las matrices de requisitos aprobadas en la fase 0» (Biblia 4.2) y no se dan al estudiante sin esa nota | Integradora del sector, 2026-11-24 (LOG-TRC-03, revisión independiente de la entrada de cierre, H9) | Abierto |
| RC-P3 | LOG-TCT-01, LOG-CED-04, LOG-CAR-02 y LOG-COM-03 | Van después de TRC-05 o dependen de su entregable (Biblia 6.2). La copia de la matriz de riesgos de seguridad del corredor en `repositorio-caso/fase-0/` lleva las marcas «[Propuesta]» y «[POR DEFINIR]» del laboratorio, preguntas abiertas y controles en «Brecha»: se lee como dice «Cómo leer la matriz de riesgos de seguridad aprobada en la fase 0» (Biblia 4.2) y no se da al estudiante sin esa nota | Integradora del sector, 2026-12-10 (LOG-TRC-05, revisión independiente de la entrada de cierre, H15) | Abierto |
| RC-P4 | La próxima entrada al registro de cambios | Corregir las 12 h de LOG-TRC-05 en `03_rutas_por_rol.md` y en el inventario (15 h 14 min). Son las horas de las nueve rutas que incluyen LOG-TRC-05: las 4, 5, 6, 8, 10, 12, 14, 15 y 26 de la sección 3 del inventario. Queda fuera de la 9.19 («Lo que no entra»: «el recálculo de las horas de las rutas que incluyen LOG-TRC-05») | Integradora del sector, 2026-12-10 (LOG-TRC-05, ficha de producción, P-E2-263) | Cerrado por la entrada de LOG-TRC-04 (sección 9.25) |
| RC-P5 | Etapa 0 de LOG-TCT-03, LOG-UMI-02 y LOG-ADM-01 | Qué meses del año de pedidos, tiempos por eslabón y novedades del corredor (Biblia 4.3) usa cada curso. No consta: la entrada de la sección 9.22 no lo fija. Los doce meses son parte del expediente de referencia; marzo, junio y septiembre son, además, los de las actividades de LOG-TRC-04 | Integradora del sector, 2026-12-11 (LOG-TRC-04, ficha de producción, P-E2-33) | Abierto |
| RC-P6 | Etapa 0 de LOG-TRC-02 | La definición interna unificada del OTIF del corredor (Biblia 8, «OTIF del corredor»; DD-19). La fila de la Biblia 4.3 que agrega la sección 9.22 escribe la regla de OTIF de la base de LOG-TRC-04; LOG-TRC-02 la confirma o la cambia por el registro de cambios. Con ella decide también la precisión de LOG-TRC-04 para los pedidos cuyas novedades se contradicen: cuenta la fecha comprometida (LOG-TRC-04: P-E2-181 y P-E2-225). No se comprobó si la precisión cambia los hechos de la 4.3, porque eso exige los meses de las actividades de LOG-TRC-04 (LOG-TRC-04: P-E2-862) | Integradora del sector, 2026-12-11 (LOG-TRC-04, ficha de producción, P-E2-49) | Abierto |
| RC-P7 | La próxima entrada al registro de cambios | Corregir las 12 h de LOG-TRC-04 en `03_rutas_por_rol.md` y en la sección 3 del inventario (12 h 54 min). Son las horas de las quince rutas que incluyen LOG-TRC-04: las 2, 4, 5, 6, 7, 9, 11, 12, 14, 15, 16, 18, 21, 23 y 25 de la sección 3 del inventario. Conviene hacerlo junto con RC-P4, porque seis de ellas (4, 5, 6, 12, 14 y 15) son también de LOG-TRC-05. Queda fuera de la 9.23 («Lo que no entra») | Integradora del sector, 2026-12-18 (LOG-TRC-04, ficha de producción, P-E0-11 y P-E2-642) | Cerrado por la entrada de LOG-TRC-04 (sección 9.25) |

## 9. Entradas aceptadas

### 9.1 Entrada de LOG-TRC-01 (etapa 4 de la unidad 1 y preparación de la unidad 2)

| Campo | Valor |
| --- | --- |
| Estado | Aceptada |
| Fecha de aceptación | 2026-11-09 |
| La acepta | Carolina Barraza, integradora del sector |
| Curso que la propone | LOG-TRC-01 |
| Entrada | `LOG-TRC-01/LOG-TRC-01_Unidad-1/para-el-equipo/02_actividad/REGISTRO-CAMBIOS_entrada_LOG-TRC-01_E4-U1.md` (propuesta el 2026-10-28; corregida el 2026-11-09) |
| Revisiones independientes | Dos, en AUDITOR · Logística, solo con la entrada y la Biblia vigente: la primera, «no aceptar todavía» (`REGISTRO-CAMBIOS_revision-independiente_2026-11-09.md`); la segunda, «aceptar con corrección» (`REGISTRO-CAMBIOS_revision-independiente-2_2026-11-09.md`). Las correcciones de la segunda las revisó la integradora, sin tercera revisión |
| Decisiones de la integradora | LOG-TRC-01: P-E5-17 y P-E5-18 |
| Archivo que cambia | `10_biblia_caso_Logística.md` |

| Sección de la Biblia | Qué cambia |
| --- | --- |
| Cabecera | Fila «Cambios integrados» y la forma de citar las decisiones y los registros de LOG-TRC-01 |
| 2.1 | Alimentos Cordillera y Altiplano Sur exportan, y Vitalia importa, por la agencia de aduanas de TransAndes; Distribuidora Andina no usa la agencia |
| 2.2 | Fila nueva: los proveedores, compradores en el exterior e importadores del corredor son empresas |
| 3.1 | El declarante y el director de aduanas suman funciones (declaraciones de corrección, AD-05, requerimientos y la aprobación única del uso de la IA en aduanas). Fila nueva del jefe de transporte. Operarios, conductores y auxiliares: a quién reporta cada puesto y dos hechos del conductor en la fase 0 |
| 4.1 | La fila «Agencia de aduanas» remite a la tabla nueva «Documentos de la agencia de aduanas» (AD-01 a AD-06). Filas nuevas: el área de Transporte y despacho (el departamento «Transporte y flota» de `01`; no cambia PEND-20) y la planilla de conductores y vehículos asignados a los viajes |
| 4.2 | Tabla nueva «Canales que aprueba la política de TRC-01»: CAN-08 (asistente de IA de la empresa, con un espacio por cliente) y CAN-09 (mensajería con cuenta empresarial), desde la aprobación de la política 1.0 en la fase 0 |
| 8 | Catorce términos nuevos (de «Mandato» a «Asistente de IA de la empresa») y el «No confundir con» de «Expediente aduanero» |

Lo que no entra, y queda como material de LOG-TRC-01: los procesos de la agencia PA-01 a PA-04; el lote de 6 tipos de documento del área de Transporte y despacho, con la empresa de seguridad y el acompañamiento de seguridad de los viajes de Altiplano Sur (ver RC-P1, sección 8); las listas de situaciones de 3 jornadas y sus canales; el resto del material del área (la llamada de voz al analista de monitoreo y los canales de voz y de papel); y la política 1.0 fuera de CAN-08 y CAN-09. El detalle está en la sección 5 de la entrada.

### 9.2 Entrada de LOG-TRC-01 (cierre del curso)

| Campo | Valor |
| --- | --- |
| Estado | Aceptada |
| Fecha de aceptación | 2026-11-12 |
| La acepta | Carolina Barraza, integradora del sector |
| Curso que la propone | LOG-TRC-01 |
| Entrada | `LOG-TRC-01/REGISTRO-CAMBIOS_entrada_LOG-TRC-01_E6-cierre.md` (propuesta el 2026-11-12; corregida ese día con la revisión independiente, sección 6 de la entrada) |
| Revisiones independientes | Una, en AUDITOR · Logística, solo con la entrada, la política 1.0 y la Biblia vigente: «aceptar con correcciones», con 11 hallazgos (1 alto, 5 medios y 5 bajos), en `LOG-TRC-01/REGISTRO-CAMBIOS_revision-independiente_E6-cierre_2026-11-12.md`. La integradora decidió las correcciones (sección 6 de la entrada) y aprobó la fila 4.2 y su nota, sin otra revisión |
| Decisiones de la integradora | LOG-TRC-01: P-E6-18 · P-E6-21 (correcciones de la revisión). Dirección pedagógica aprobó que las 26 rutas suban 2 h (Amparo, 2026-11-12, por mensaje; P-E6-22) |
| Archivos que cambian | `10_biblia_caso_Logística.md` · `fichas/LOG-TRC-01.md` · `04_fichas_cursos.md` · `03_rutas_por_rol.md` · `INVENTARIO-Logística.md` · nuevo: `repositorio-caso/fase-0/politica_uso_ia_transandes_v1-0.md` |

| Archivo y sección | Qué cambia |
| --- | --- |
| Biblia, cabecera | La fila «Cambios integrados» cita la primera entrada como «sección 9.1» (antes decía «sección 9») y suma esta: «Entrada de cierre de LOG-TRC-01, aceptada por la integradora el [fecha de aplicación] después de una revisión independiente (`00_REGISTRO_CAMBIOS.md`, sección 9.2): sección 4.2» (H7) |
| Biblia, 4.2 | Fila «Política de uso de IA de TransAndes»: la columna «Fuente» cita la copia y el registro de la aprobación del comité de la 2.2 (sección 1 de la entrada, «Cómo la cita la Biblia»). Nota nueva «Cómo leer la política 1.0 copiada», debajo de la tabla principal. En el párrafo de «Canales que aprueba la política de TRC-01», los cursos que cambian después las reglas de la IA suman TIC-02, CED-04 y COM-03 (H1 a H6) |
| `repositorio-caso/fase-0/` | Carpeta nueva con la política 1.0, copia idéntica del archivo del curso (sección 1 de la entrada) |
| `fichas/LOG-TRC-01.md` y `04_fichas_cursos.md` | El texto del anexo: duración de unas 10 h, actividades por unidad, réplica en dos niveles, clases de configuración, medición y aceleración por grupo, paquete de aprobación, cuatro fallas, títulos de las clases y los errores que ocurrieron en los laboratorios (divergencias 2 a 21 de la ficha de producción) |
| `03_rutas_por_rol.md` | La «Duración total» de las 26 rutas sube 2 h (sección 3 de la entrada) |
| `INVENTARIO-Logística.md` | Sección 3, columna «Horas»: +2 h en las 26 rutas. Sección 4, fila de LOG-TRC-01: la duración y la evidencia, alineadas con la ficha nueva (sección 3 de la entrada, H10) |
| Registro, sección 5 («Documentos nuevos») | Fila nueva: `repositorio-caso/fase-0/politica_uso_ia_transandes_v1-0.md`, entregable de la fase 0 de TRC-01, copia idéntica del laboratorio |
| Todos los archivos que cambian | Se escriben con fin de línea LF, como están hoy, y el texto de la ficha se toma de `FICHA-COMERCIAL_LOG-TRC-01_propuesta.md` (H11) |

Lo que no entra: el resto del contenido de la política 1.0 en la Biblia (como en 9.1, solo CAN-08 y CAN-09 son hechos del caso), y la creación del repositorio del caso según `kit/27`.

### 9.3 Entrada de LOG-TRC-05 (etapa 0)

| Campo | Valor |
| --- | --- |
| Estado | Aceptada |
| Fecha de aceptación | 2026-11-13 |
| La acepta | Carolina Barraza, integradora del sector |
| Curso que la propone | LOG-TRC-05 |
| Entrada | `LOG-TRC-05/diseno-instruccional/REGISTRO-CAMBIOS_entrada_LOG-TRC-05_E0.md` (propuesta el 2026-11-13; corregida ese día con las tres revisiones independientes, secciones 7, 8 y 9 de la entrada) |
| Revisiones independientes | Tres, en AUDITOR · Logística, solo con la entrada, el lote 6 y la Biblia vigente, cada una en una conversación nueva, el 2026-11-13: la primera, «aceptar con corrección» (`LOG-TRC-05/diseno-instruccional/AUD-RC_E0_veredicto.md`); la segunda, «aceptar con corrección» (`LOG-TRC-05/diseno-instruccional/AUD-RC_E0_veredicto-2.md`); la tercera, «aceptar con corrección» (`LOG-TRC-05/diseno-instruccional/AUD-RC_E0_veredicto-3.md`). Las correcciones de la tercera las revisó la integradora, sin cuarta revisión |
| Cierra | RC-P1 (sección 8) |
| Decisiones de la integradora | LOG-TRC-05: P-E0-2 · PE-4 · TRC05-DD-14 a TRC05-DD-16 · TRC05-DD-19 · TRC05-DD-22 a TRC05-DD-33 |
| Archivos que cambian | `10_biblia_caso_Logística.md` · `00_REGISTRO_CAMBIOS.md` |

| Archivo y sección | Qué cambia |
| --- | --- |
| Biblia, cabecera | La fila «Cambios integrados» suma esta entrada: «Entrada de LOG-TRC-05 (etapa 0), aceptada por la integradora el 2026-11-13 después de tres revisiones independientes (`00_REGISTRO_CAMBIOS.md`, sección 9.3): secciones 2.2, 3.1, 4.1, 7.2 y 9». El párrafo «Forma de citar» suma las decisiones de la ficha de LOG-TRC-05 y la forma de citar un recurso de actividad de un curso («LOG-TRC-01: lote 6, fila 6») |
| Biblia, 2.2 | Fila nueva «Empresas de seguridad», después de «Navieras y aerolíneas»: solo lo que dice la fila 6 del lote 6 |
| Biblia, 3.1 | El gerente de CEDI responde por el control de acceso y el circuito cerrado de la zona de consolidación de la carga, que ejecuta el jefe de bodega (fila nueva); no consta en cuál o cuáles CEDI ni si es una o varias (PEND-25). El planeador de transporte maneja la solicitud de acompañamiento de seguridad de un viaje de Altiplano Sur. Fila nueva «Analista financiero y de facturación»: paga a los transportadores terceros y recibe sus solicitudes de cambio de cuenta bancaria |
| Biblia, 4.1 | Fila nueva «Solicitud de acompañamiento de seguridad para un viaje de Altiplano Sur», tipo de documento con los campos del lote 6, sin valores; remite a la 7.2 |
| Biblia, 7.2 | Fila nueva, después de la de medicamentos controlados (que no cambia): los valores de una solicitud de acompañamiento de seguridad, en todos sus campos, reales o sintéticos, nunca entran a una herramienta de IA; los laboratorios trabajan con el tipo de documento sin valores |
| Biblia, 9 | PEND-25, nuevo: en cuál o cuáles CEDI está la zona de consolidación de la carga, y si es una o varias; relacionado con PEND-12. Lo decide la etapa 2 de LOG-TRC-05 o el curso que lo necesite. PEND-22 a PEND-24 ya los usa `ORDEN-PRODUCCION-Logística.md` |
| Registro, sección 8 | RC-P1: «Cerrado por la entrada de LOG-TRC-05 (sección 9.3)» |

Lo que no entra (sección 5 de la entrada): otros servicios de la empresa de seguridad; en qué CEDI se consolida la carga (PEND-25); los otros cinco tipos de documento del lote 6; el registro de incidentes y cuasi incidentes del corredor, que produce LOG-TRC-05 en su etapa 2 como material del caso; los contactos de cada cliente y la orden de retiro de carga; y la verificación por un canal conocido, incluida la de los cambios de cuenta bancaria, que entra al caso con la matriz de TRC-05 al cerrar el curso.

### 9.4 Entrada de LOG-TRC-03 (etapa 1)

| Campo | Valor |
| --- | --- |
| Estado | Aceptada |
| Fecha de aceptación | 2026-11-19 |
| La acepta | Carolina Barraza, integradora del sector |
| Curso que la propone | LOG-TRC-03 |
| Entrada | `LOG-TRC-03/diseno-instruccional/REGISTRO-CAMBIOS_entrada_LOG-TRC-03_E1.md` (propuesta el 2026-11-19, al cerrar la etapa 1; corregida ese día con las dos revisiones independientes y las decisiones de la responsable, sección 8 de la entrada) |
| Revisiones independientes | Dos, en AUDITOR · Logística, cada una en una conversación nueva, solo con la entrada, la Biblia vigente, `LOG-TRC-03.md` y `04_fichas_cursos.md`, el 2026-11-19: la primera, «no aceptar todavía» (`LOG-TRC-03/diseno-instruccional/AUD-RC_E1_veredicto.md`); la segunda, «aceptar con corrección» (`LOG-TRC-03/diseno-instruccional/AUD-RC_E1_veredicto-2.md`). Las correcciones de la segunda las revisó la integradora, sin tercera revisión, como en la 9.2 |
| Cierra | PEND-18 de la Biblia (rango de temperatura de Vitalia) |
| Decisiones de la integradora | LOG-TRC-03: P-E0-2 · P-E0-3 · decisiones de la responsable del sector sobre PEND-18 (registro de decisiones de la ficha de producción, filas 13 y 31) · TRC03-DD-13 · TRC03-DD-21 · cierre de PE-E1-2 (fila 22) |
| Archivos que cambian | `10_biblia_caso_Logística.md` · `fichas/LOG-TRC-03.md` · `04_fichas_cursos.md` · `00_REGISTRO_CAMBIOS.md` |

| Archivo y sección | Qué cambia |
| --- | --- |
| Biblia, cabecera | La fila «Cambios integrados» suma esta entrada: «Entrada de LOG-TRC-03 (etapa 1), aceptada por la integradora el 2026-11-19 después de dos revisiones independientes (`00_REGISTRO_CAMBIOS.md`, sección 9.4): secciones 3.1, 4.1, 5, 5.1 y 9». El párrafo «Forma de citar» suma las decisiones de la ficha de LOG-TRC-03 y la forma de citar un material compartido de un curso (C1, C2) |
| Biblia, 3.1 | El gerente de CEDI es dueño de los procedimientos del CEDI y aprueba sus cambios. El coordinador HSEQ y el gerente comercial aprueban la matriz de requisitos de cada cliente desde TRC-03 (fase 0); el ejecutivo de cuenta de Cordillera revisa la fila de su cliente. Fila nueva «Analista de calidad»: lleva el control de documentos (C3 a C6) |
| Biblia, 4.1 | Cuatro filas nuevas, como material que existe antes del programa: contratos vigentes de los cuatro clientes, propuesta comercial de Andina, procedimiento de recepción de contenedores del CEDI 2 y su versión impresa anterior. La fila de los contratos reconoce lo que ya consta y no autoriza cargarlos en CAN-08 ni en ninguna otra herramienta de IA (C7) |
| Biblia, 5 | La introducción pasa de tres casos de cifras en conflicto a dos, sin PEND-18 (C12) |
| Biblia, 5.1 | Fila «Rango de temperatura de Vitalia»: por producto, los medicamentos refrigerados entre 2 y 8 grados con registro continuo, varios productos entre 15 y 25 grados y dos productos congelados; estado «Decidida por la responsable del sector (LOG-TRC-03: P-E0-3)», explicado en la fila; lo de HSQ-02 sigue sujeto a DD-16 (C8) |
| Biblia, 9 | PEND-18: «Cerrado por LOG-TRC-03: P-E0-3 (rango por producto, sección 5.1)» (C9) |
| `fichas/LOG-TRC-03.md` y `04_fichas_cursos.md`, Contexto | «Vitalia exige entre 2 y 8 grados con registro continuo» pasa a «… para sus medicamentos refrigerados» (C10, C11) |
| `04_fichas_cursos.md`, bloque de LOG-TRC-03 | H7 (tres frases: cuatro clientes de TransAndes) y H19 (el celular en bloques cortos), que `LOG-TRC-03.md` ya tenía y `04` no. Después del cambio, el bloque es igual a `LOG-TRC-03.md` (C13 a C16) |

Lo que no entra (sección 4 de la entrada): el límite de duración de las excursiones de temperatura de Vitalia (PE-E0-3); los valores de los contratos que no constan, que entran con el material de la etapa 2; la lista maestra de documentos del corredor; la versión de práctica del contrato (PE-E4-3) y el segundo procedimiento del caso (PE-E4-1), de la etapa 4; la matriz de ejemplo sembrada; las divergencias 1 a 28 con la ficha comercial, que se aplican al publicar el curso; y los términos del glosario.

### 9.5 Entrada de LOG-TRC-03 (etapa 4, unidad 1) · «Novedad de la recepción»

| Campo | Valor |
| --- | --- |
| Estado | Aceptada |
| Fecha de aceptación | 2026-11-19 |
| La acepta | Carolina Barraza, integradora del sector |
| Curso que la propone | LOG-TRC-03 |
| Entrada | `LOG-TRC-03/diseno-instruccional/REGISTRO-CAMBIOS_entrada_LOG-TRC-03_E4-U1_novedad.md` (propuesta el 2026-11-19, en la etapa 4 de la unidad 1, después de que AUDITOR encontró «novedad» en el material de A1.1 con otro sentido que el de la sección 8; corregida ese día con las cuatro revisiones independientes y las decisiones de la responsable, sección 4 de la entrada) |
| Revisiones independientes | Cuatro, en AUDITOR · Logística, cada una en una conversación nueva, solo con la entrada, la Biblia vigente y el glosario general (la tercera y la cuarta, también con el procedimiento citado), el 2026-11-19: las cuatro, «aceptar con corrección» (`LOG-TRC-03/diseno-instruccional/AUD-RC_E4-U1_novedad_veredicto.md`, `-2.md`, `-3.md` y `-4.md`). La corrección de forma de la cuarta (la ruta del procedimiento, detrás del ejemplo de LOG-TRC-01) la revisó la integradora, sin quinta revisión, como en la 9.2 y la 9.4 |
| Cierra | — |
| Decisiones de la integradora | Decisión de la responsable del sector, P-E4-6 de LOG-TRC-03 (registro de decisiones de la ficha de producción, fila 55) · decisiones al responder la segunda y la tercera revisión (fuente en el material compartido; forma de citar «P-Ee-n de LOG-XXX-nn»; un contenedor con problema de sello no se recibe «con novedad») |
| Archivos que cambian | `10_biblia_caso_Logística.md` · `00_REGISTRO_CAMBIOS.md` |

| Archivo y sección | Qué cambia |
| --- | --- |
| Biblia, cabecera | La fila «Cambios integrados» suma esta entrada: «Entrada de LOG-TRC-03 (etapa 4, unidad 1), aceptada por la integradora el 2026-11-19 después de cuatro revisiones independientes; la corrección de forma de la cuarta la revisó la integradora (`00_REGISTRO_CAMBIOS.md`, sección 9.5): sección 8 y «Forma de citar»» (C2). El párrafo «Forma de citar» cambia la frase de las decisiones de la responsable del sector a «P-Ee-n de LOG-XXX-nn», de cualquier etapa (C3), y suma la ruta del procedimiento de recepción de contenedores del CEDI 2 como material compartido de LOG-TRC-03, detrás del ejemplo de LOG-TRC-01 (C4) |
| Biblia, 8 | Fila «Novedad»: su «No confundir con» suma «Novedad de la recepción». Fila nueva «Novedad de la recepción», término compuesto: lo que se registra al recibir un contenedor en el CEDI 2, según su procedimiento de recepción (diferencias de cantidad, empaques dañados o problemas con el sello); un contenedor con problema de sello no se recibe «con novedad» y no se abre (C1) |

Lo que no entra (sección 2 de la entrada): el procedimiento de recepción y sus pasos; la hoja de novedades de la recepción como documento y quién la firma; quién escribe las novedades (G4 de C1.1B); cómo reciben los otros CEDI; la fila «Excepción», que no cambia.

### 9.6 Entrada de LOG-TRC-03 (etapa 5, unidad 1) · Límite de duración de las excursiones de Vitalia

| Campo | Valor |
| --- | --- |
| Estado | Aceptada |
| Fecha de aceptación | 2026-11-20 |
| La acepta | Carolina Barraza, integradora del sector |
| Curso que la propone | LOG-TRC-03 |
| Entrada | `LOG-TRC-03/diseno-instruccional/REGISTRO-CAMBIOS_entrada_LOG-TRC-03_PE-E0-3.md` (propuesta el 2026-11-20, al cerrar la etapa 5 de la unidad 1 y antes del material de la unidad 2; corregida ese día con las dos revisiones independientes, sección 4 de la entrada) |
| Revisiones independientes | Dos, en AUDITOR · Logística, cada una en una conversación nueva, solo con la entrada y la Biblia vigente, el 2026-11-20: «aceptar con corrección» y «aceptar con correcciones de forma» (`LOG-TRC-03/diseno-instruccional/AUD-RC_PE-E0-3_veredicto.md` y `-2.md`). Las correcciones de forma de la segunda las revisó la integradora |
| Cierra | PE-E0-3 de LOG-TRC-03 (valor del límite de duración de las excursiones de Vitalia) |
| Decisiones de la integradora | Decisión de la responsable del sector, P-E0-3 de LOG-TRC-03 (rango por producto con límite de duración) · Decisión de la responsable del sector, P-E5-1 de LOG-TRC-03 (30 minutos; ficha de producción, sección 10, fila 76) · correcciones de la primera revisión (fila 77) · orden del registro por aceptación: esta entrada es la 9.6, la de LOG-TRC-05 sobre el registro de incidentes pasa a la 9.7 y la de la revisión por dirección pedagógica a la 9.8 |
| Archivos que cambian | `10_biblia_caso_Logística.md` · `00_REGISTRO_CAMBIOS.md` |

| Archivo y sección | Qué cambia |
| --- | --- |
| Biblia, cabecera | La fila «Cambios integrados» suma esta entrada: «Entrada de LOG-TRC-03 (etapa 5, unidad 1), aceptada por la integradora el 2026-11-20 después de dos revisiones independientes; las correcciones de forma de la segunda las revisó la integradora (`00_REGISTRO_CAMBIOS.md`, sección 9.6): secciones 4.1 y 5.1» (C3) |
| Biblia, 4.1 | Fila «Contratos vigentes…»: «Lo que ya consta» suma el límite de duración de las excursiones de Vitalia (sección 5.1) (C2) |
| Biblia, 5.1 | Fila nueva «Límite de duración de las excursiones de temperatura de Vitalia», debajo de «Rango de temperatura de Vitalia»: ninguna excursión de temperatura puede durar más de 30 minutos seguidos; el rango de cada producto es el de la fila anterior; lo fija el contrato vigente de Vitalia; no cambia el OTIF de Vitalia (C1) |

Lo que no entra (sección 2 de la entrada): el texto exacto de la cláusula del contrato de Vitalia; un límite acumulado por viaje o temperaturas extremas; la respuesta a una excursión (a quién se avisa, cuándo, la cuarentena y qué se hace con el producto); el rango de los productos congelados y valores distintos de duración por producto.

### 9.7 Entrada de LOG-TRC-03 (etapa 5, unidad 1) · Contrato vigente de Vitalia

| Campo | Valor |
| --- | --- |
| Estado | Aceptada |
| Fecha de aceptación | 2026-11-20 |
| La acepta | Carolina Barraza, integradora del sector |
| Curso que la propone | LOG-TRC-03 |
| Entrada | `LOG-TRC-03/diseno-instruccional/REGISTRO-CAMBIOS_entrada_LOG-TRC-03_contrato-Vitalia.md` (propuesta el 2026-11-20, antes del material de la unidad 2, para el laboratorio de C2.2B; corregida ese día con las dos revisiones independientes, sección 4 de la entrada) |
| Revisiones independientes | Dos, en AUDITOR · Logística, cada una en una conversación nueva, solo con la entrada y la Biblia vigente, el 2026-11-20: «aceptar con correcciones» las dos (`LOG-TRC-03/diseno-instruccional/AUD-RC_contrato-Vitalia_veredicto.md` y `-2.md`). Las correcciones de forma de la segunda las revisó la integradora |
| Cierra | Los valores del contrato de Vitalia que necesita el laboratorio de C2.2B de LOG-TRC-03 |
| Decisiones de la integradora | Decisión de la responsable del sector, P-E5-2 de LOG-TRC-03 (valores V1 a V7; ficha de producción, sección 10, fila 78) · Decisión de la responsable del sector, P-E5-3 de LOG-TRC-03 (registro continuo solo de los refrigerados durante el viaje; el rango de los congelados y las instrucciones de empaque los da Vitalia; la sección 3.1 no cambia; fila 79) · etiqueta «(etapa 5, unidad 1)» · orden del registro por aceptación: esta entrada es la 9.7; la de LOG-TRC-05 sobre el registro de incidentes pasa a la 9.8 y la de la revisión por dirección pedagógica a la 9.9 |
| Archivos que cambian | `10_biblia_caso_Logística.md` · `00_REGISTRO_CAMBIOS.md` |

| Archivo y sección | Qué cambia |
| --- | --- |
| Biblia, cabecera | La fila «Cambios integrados» suma esta entrada: «Entrada de LOG-TRC-03 (etapa 5, unidad 1), aceptada por la integradora el 2026-11-20 después de dos revisiones independientes; las correcciones de forma de la segunda, que revisó la integradora (`00_REGISTRO_CAMBIOS.md`, sección 9.7): sección 4.1» (C3) |
| Biblia, 4.1 | Fila «Contratos vigentes…»: «Lo que ya consta» de Vitalia remite a la fila nueva (C2). Fila nueva «Contrato vigente de Vitalia», debajo: versión 3, vigente desde antes del programa; rango y límite de la 5.1 por línea de producto, con la reserva de HSQ-02; los congelados remiten al rango que indica Vitalia; registro continuo de los refrigerados durante el viaje y registro de cada envío a Calidad de Vitalia (obligación 3); guía y registro con cada envío; entrega el día acordado en cada pedido; empaque y apilamiento según las instrucciones de Vitalia; segregación frente a químicos de limpieza y mercancías peligrosas que no sean de Vitalia; lo que no consta (C1) |

Lo que no entra (sección 2 de la entrada): el texto exacto de las cláusulas; nombres o códigos de productos; el rango de los congelados; las especificaciones de empaque y cómo se separan los alcoholes y aerosoles propios de Vitalia; el intervalo de lectura del registro, la hora o ventana de entrega y otros requisitos de almacenamiento en el CEDI; a quién se escala cada requisito; una fecha de calendario de la vigencia.

### 9.8 Entrada de LOG-TRC-03 (etapa 2, unidad 2) · Contrato vigente de Distribuidora Andina

| Campo | Valor |
| --- | --- |
| Estado | Aceptada |
| Fecha de aceptación | 2026-11-20 |
| La acepta | Carolina Barraza, integradora del sector |
| Curso que la propone | LOG-TRC-03 |
| Entrada | `LOG-TRC-03/diseno-instruccional/REGISTRO-CAMBIOS_entrada_LOG-TRC-03_contrato-Andina.md` (propuesta el 2026-11-20, en la etapa 2 de la unidad 2, para el laboratorio de C2.1B; corregida ese día con la revisión independiente, sección 4 de la entrada) |
| Revisiones independientes | Una, en AUDITOR · Logística, en una conversación nueva, solo con la entrada y la Biblia vigente, el 2026-11-20: «aceptar con correcciones de forma» (`LOG-TRC-03/diseno-instruccional/AUD-RC_contrato-Andina_veredicto.md`). Las correcciones de forma las revisó la integradora, que sumó C5 |
| Cierra | Los valores del contrato de Andina y de su propuesta comercial que necesita el laboratorio de C2.1B de LOG-TRC-03 |
| Decisiones de la integradora | Decisión de la responsable del sector, P-E2-7 de LOG-TRC-03 (contrato; ficha de producción, sección 10, fila 81) · Decisión de la responsable del sector, P-E2-8 de LOG-TRC-03 (propuesta; fila 82) · C5: la frase de la 9.7 en «Cambios integrados» se completa como en la 9.5 y la 9.6 · orden del registro por aceptación: esta entrada es la 9.8; la de LOG-TRC-05 sobre el registro de incidentes pasa a la 9.9 y la de la revisión por dirección pedagógica a la 9.10 |
| Archivos que cambian | `10_biblia_caso_Logística.md` · `00_REGISTRO_CAMBIOS.md` |

| Archivo y sección | Qué cambia |
| --- | --- |
| Biblia, cabecera | La fila «Cambios integrados» suma esta entrada: «Entrada de LOG-TRC-03 (etapa 2, unidad 2), aceptada por la integradora el 2026-11-20 después de una revisión independiente; las correcciones de forma de la primera las revisó la integradora (`00_REGISTRO_CAMBIOS.md`, sección 9.8): sección 4.1 y «Cambios integrados»» (C4), y en el texto de la 9.7 «, que revisó la integradora» pasa a « las revisó la integradora» (C5) |
| Biblia, 4.1 | Fila «Contratos vigentes…»: «Lo que ya consta» de Vitalia y de Andina remite a sus filas (C2). Fila nueva «Contrato vigente de Distribuidora Andina», debajo de la de Vitalia: versión 1, vigente desde antes del programa; ventana de entrega a los tenderos de 6 a 10 de la mañana; cobro contra entrega en dos regiones, sin nombrarlas; cada entrega con su guía; sin requisitos de temperatura ni de segregación; lo que no consta (C1). Fila «Propuesta comercial de Distribuidora Andina»: su ventana es de 8 de la mañana al mediodía, y la fuente cita P-E2-8 (C3) |

Lo que no entra (sección 2 de la entrada): el texto exacto de las cláusulas del contrato y de la propuesta; los nombres de las dos regiones; requisitos de empaque y apilamiento y una fecha de calendario de la vigencia; quién entrega o cobra en la ruta y cómo se cuenta el OTIF de Andina; que los contratos del caso puedan cargarse en una herramienta de IA (G16).

### 9.9 Entrada de LOG-TRC-03 (etapa 4, unidad 2) · Contratos vigentes de Alimentos Cordillera y Altiplano Sur, y versión de práctica del de Cordillera

| Campo | Valor |
| --- | --- |
| Estado | Aceptada |
| Fecha de aceptación | 2026-11-21 |
| La acepta | Carolina Barraza, integradora del sector |
| Curso que la propone | LOG-TRC-03 |
| Entrada | `LOG-TRC-03/diseno-instruccional/REGISTRO-CAMBIOS_entrada_LOG-TRC-03_contratos-Cordillera-Altiplano.md` (propuesta el 2026-11-21, en la etapa 4 de la unidad 2, para A2.1, el laboratorio de C3.2B y la alternativa del nivel matriz de A3.1 y A3.2; corregida ese día con tres revisiones, secciones 4 a 6 de la entrada) |
| Revisiones independientes | Tres, en AUDITOR · Logística, cada una en una conversación nueva, solo con la entrada y la Biblia vigente, el 2026-11-21: «aceptar con corrección» en las tres, sin hallazgos altos (`LOG-TRC-03/diseno-instruccional/AUD-RC_contratos-Cordillera-Altiplano_veredicto.md`, `…_veredicto-2.md` y `…_veredicto-3.md`). Las correcciones de la tercera (una frase de «no consta» y forma) las revisó la integradora, sin cuarta revisión |
| Cierra | Los requisitos de los contratos de Cordillera y Altiplano Sur que necesitan A2.1 y el laboratorio de C3.2B de LOG-TRC-03, y la versión de práctica de la alternativa del nivel matriz de la unidad 3 (PE-E4-3 de LOG-TRC-03) |
| Decisiones de la integradora | Decisión de la responsable del sector, P-E4-7 de LOG-TRC-03 (contratos; ficha de producción, sección 10, fila 94) · Decisión de la responsable del sector, P-E4-8 de LOG-TRC-03 (versión de práctica; fila 95) · la versión de práctica va en la 4.3, «Material del profesor», no en la 4.1: una versión de práctica no existe antes del programa · después de la segunda revisión de AUDITOR, lo que es forma o frases de «no consta» que no agregan hechos lo revisa la integradora; solo vuelve a AUDITOR una corrección que agrega o cambia un hecho del caso (ficha de LOG-TRC-03, fila 103) · orden del registro por aceptación: esta entrada es la 9.9; la de LOG-TRC-05 sobre el registro de incidentes pasa a la 9.10 y la de la revisión por dirección pedagógica a la 9.11 |
| Archivos que cambian | `10_biblia_caso_Logística.md` · `00_REGISTRO_CAMBIOS.md` |

| Archivo y sección | Qué cambia |
| --- | --- |
| Biblia, cabecera | La fila «Cambios integrados» suma esta entrada: «Entrada de LOG-TRC-03 (etapa 4, unidad 2), aceptada por la integradora el 2026-11-21 después de tres revisiones independientes; las correcciones de la tercera las revisó la integradora (`00_REGISTRO_CAMBIOS.md`, sección 9.9): secciones 4.1 y 4.3» (C4) |
| Biblia, 4.1 | Fila «Contratos vigentes…»: «Lo que ya consta» remite a las filas de los cuatro contratos, y lo que no consta o no mencionan entra por el registro de cambios, salvo lo que la fila ya fija o envía a la G16 (C2). Dos filas nuevas, debajo de «Propuesta comercial de Distribuidora Andina»: «Contrato vigente de Alimentos Cordillera» (versión 2: estibas de galletas como máximo dos de alto y sin otra carga encima; separación de los químicos de limpieza en la unidad de transporte y la zona de almacenamiento, para la carga que Cordillera le entrega a TransAndes; guía; llegada al puerto antes del cierre del buque; lo que no trae y lo que no consta) y «Contrato vigente de Altiplano Sur» (versión 1: el concentrado viaja cubierto todo el viaje; vehículos limpios y sin restos de otras cargas; guía; entrega en el puerto el día acordado; lo que no trae y lo que no consta) (C1) |
| Biblia, 4.3 | Fila nueva «Versión de práctica del contrato de Alimentos Cordillera», debajo de «Expediente de referencia»: material de la actividad de LOG-TRC-03, que no existe en el caso ni es material compartido entre cursos; tres de alto, el muelle en la separación y el número de sello en la guía; las demás cláusulas, iguales (C3) |

Lo que no entra (sección 2 de la entrada): el texto exacto de las cláusulas de los dos contratos y de la versión de práctica; un segundo procedimiento del caso para la réplica (PE-E4-1 de LOG-TRC-03), que va en otra entrada; valores de una solicitud de acompañamiento de seguridad, rutas u horarios; cláusulas de la agencia de aduanas; una fecha de calendario de la vigencia, la hora de cierre de cada buque, qué decía la versión 1 del contrato de Cordillera y requisitos de empaque; que los contratos del caso puedan cargarse en una herramienta de IA (G16).

### 9.10 Entrada de LOG-TRC-03 (etapa 4, unidad 2) · Empaque y apilamiento en los contratos de Andina, Cordillera y Altiplano Sur

| Campo | Valor |
| --- | --- |
| Estado | Aceptada |
| Fecha de aceptación | 2026-11-21 |
| La acepta | Carolina Barraza, integradora del sector |
| Curso que la propone | LOG-TRC-03 |
| Entrada | `LOG-TRC-03/diseno-instruccional/REGISTRO-CAMBIOS_entrada_LOG-TRC-03_empaque-contratos.md` (propuesta el 2026-11-21, en la etapa 4 de la unidad 2, después de la revisión de AUDITOR del material de las actividades A2.1 y A2.2; corregida ese día con dos revisiones, secciones 4 y 5 de la entrada) |
| Revisiones independientes | Dos, en AUDITOR · Logística, cada una en una conversación nueva, solo con la entrada y la Biblia vigente, el 2026-11-21: «aceptar con correcciones» y «aceptar con corrección» (`LOG-TRC-03/diseno-instruccional/AUD-RC_empaque_veredicto.md` y `…_veredicto-2.md`). Las correcciones de la segunda (una frase quitada de la entrada, una de «no consta» y una aclaración de forma) las revisó la integradora, según su regla (ficha de LOG-TRC-03, fila 103) |
| Cierra | La contradicción entre la Biblia («no constan» los requisitos de empaque y apilamiento de Andina y Altiplano Sur ni las especificaciones de empaque de Cordillera) y los contratos de práctica y las matrices de las actividades de la unidad 2 de LOG-TRC-03, que dicen que el contrato no trae esos requisitos (hallazgo M1 de la revisión del material) |
| Decisiones de la integradora | Decisión de la responsable del sector, P-E4-12 de LOG-TRC-03 (ficha de producción, sección 10, fila 110) · la carga cubierta de Altiplano Sur no se clasifica como empaque y apilamiento, sin agregar un hecho (corrección H1 de la segunda revisión) · si el apilamiento de Cordillera alcanza las galletas que TransAndes mueve por cuenta de Andina queda como «no consta», junto con la separación · orden del registro por aceptación: esta entrada es la 9.10; la de LOG-TRC-05 sobre el registro de incidentes pasa a la 9.11 y la de la revisión por dirección pedagógica a la 9.12 |
| Archivos que cambian | `10_biblia_caso_Logística.md` · `00_REGISTRO_CAMBIOS.md` |

| Archivo y sección | Qué cambia |
| --- | --- |
| Biblia, cabecera | La fila «Cambios integrados» suma esta entrada: «Entrada de LOG-TRC-03 (etapa 4, unidad 2), aceptada por la integradora el 2026-11-21 después de dos revisiones independientes; las correcciones de la segunda las revisó la integradora (`00_REGISTRO_CAMBIOS.md`, sección 9.10): sección 4.1» (C6) |
| Biblia, 4.1 | Fila «Contrato vigente de Distribuidora Andina»: no trae requisitos de empaque y apilamiento, que salen de lo que no consta, y la fuente suma P-E4-12 (C1 y C2). Fila «Contrato vigente de Alimentos Cordillera»: no trae requisitos de empaque, que salen de lo que no consta; el «no consta» del alcance frente a Andina nombra la separación y el apilamiento; la fuente suma P-E4-12 (C3 y C4). Fila «Contrato vigente de Altiplano Sur»: no trae requisitos de empaque y apilamiento, que salen de lo que no consta, y la fuente suma P-E4-12 (C5) |

Lo que no entra (sección 2 de la entrada): el texto de los contratos de práctica, que ya no traen esas cláusulas; el apilamiento de Cordillera, que su contrato ya trae; Vitalia, cuyo contrato trae el empaque y el apilamiento; los demás «no constan» de las tres filas.

### 9.11 Entrada de LOG-TRC-05 (etapa 2, unidad 1) · Registro de incidentes y cuasi incidentes de seguridad del corredor

| Campo | Valor |
| --- | --- |
| Estado | Aceptada |
| Fecha de aceptación | 2026-11-20 |
| La acepta | Carolina Barraza, integradora del sector |
| Curso que la propone | LOG-TRC-05 |
| Entrada | `LOG-TRC-05/diseno-instruccional/REGISTRO-CAMBIOS_entrada_LOG-TRC-05_E2-U1_registro-incidentes.md` (propuesta el 2026-11-20, en la etapa 2 de la unidad 1, para los laboratorios de C1.1B y C1.2B; corregida ese día con las tres revisiones independientes, secciones 6 a 8 de la entrada; número y Biblia de partida ajustados el 2026-11-23) |
| Material que describe | `LOG-TRC-05/LAB_LOG-TRC-05/3_material-compartido/registro_incidentes_seguridad_corredor_12-meses.md` (SHA-256 560c58a8…) |
| Revisiones independientes | Tres, en AUDITOR · Logística, cada una en una conversación nueva, con la entrada, el registro, la política de uso de IA 1.0 y la Biblia vigente, el 2026-11-20: «no aceptar todavía», «no aceptar todavía» y «aceptar con correcciones», sin altos (`LOG-TRC-05/diseno-instruccional/AUD-RC_E2-U1_veredicto.md`, `-2.md` y `-3.md`). Las correcciones de la tercera las revisó la integradora, sin cuarta revisión. Las entradas 9.7 a 9.10, aplicadas después de las revisiones, se comprobaron contra los 40 eventos el 2026-11-23, sin contradicciones. El extracto sin generalizar de la clase 1.1 no entró a ninguna revisión |
| Cierra | Ningún pendiente. Da al caso los incidentes y cuasi incidentes de los que parte la matriz de riesgos de TRC-05 (sección 4.2), que ningún documento del caso registraba, y los dos cuasi incidentes del falso transportista que cita su ficha comercial |
| Decisiones de la integradora | Decisiones de la responsable de LOG-TRC-05 (ficha de producción, sección 10): P-E2-16 a P-E2-27 (correcciones de las tres revisiones; P-E2-17, definición de incidente y cuasi incidente; P-E2-20, el registro se trata como Interno mientras G11 siga abierta) · P-E2-28 y P-E2-29 (aceptación sin cuarta revisión) · P-E2-30 (orden del registro por aceptación: esta entrada es la 9.11 y la de la revisión por dirección pedagógica, la 9.12) |
| Archivos que cambian | `10_biblia_caso_Logística.md` · `00_REGISTRO_CAMBIOS.md` |

| Archivo y sección | Qué cambia |
| --- | --- |
| Biblia, cabecera | La fila «Cambios integrados» suma esta entrada: «Entrada de LOG-TRC-05 (etapa 2, unidad 1), aceptada por la integradora el 2026-11-20 después de tres revisiones independientes; las correcciones de la tercera las revisó la integradora (`00_REGISTRO_CAMBIOS.md`, sección 9.11): secciones 3.1, 4.1 y 8 y «Forma de citar»». En «Forma de citar», las decisiones de LOG-TRC-05 se citan «LOG-TRC-05: P-Ee-n» (la decisión n de la etapa e), y se suma la ruta del registro como material compartido |
| Biblia, 3.1 | Fila «Coordinador HSEQ»: consolida el registro de incidentes y cuasi incidentes de seguridad del corredor (sección 4.1). Fila nueva «Jefe de torre de control», debajo de «Analista de monitoreo»: dirige el departamento de torre de control, con sus analistas de monitoreo, y reporta al coordinador HSEQ los eventos de seguridad del corredor que detecta la torre |
| Biblia, 4.1 | Fila nueva «Registro de incidentes y cuasi incidentes de seguridad del corredor», debajo de «Certificaciones»: 40 eventos de los doce meses del año calendario anterior al del inicio del programa, en los cinco eslabones, 19 incidentes y 21 cuasi incidentes de seis tipos de riesgo; quién lo consolida y quién le reporta; sus campos; los dos cuasi incidentes del falso transportista, en el CEDI; la versión de HSEQ, que no entra a ninguna herramienta de IA, y la versión generalizada que usan los cursos, que LOG-TRC-05 trata como Interno mientras G11 siga abierta, en un espacio de CAN-08 sin documentos de clientes |
| Biblia, 8 | Filas «Excepción» y «Novedad»: si el evento es de uno de los seis tipos de riesgo de seguridad del corredor, es también un incidente o cuasi incidente de seguridad. Fila nueva «Incidente de seguridad · Cuasi incidente de seguridad», debajo de «Novedad de la recepción»: incidente, el evento ocurrió; cuasi incidente, se detectó o se detuvo antes de ocurrir; su relación con el «incidente» de la política de uso de IA 1.0 (G15 y G22) |

Lo que no entra (sección 4 de la entrada): cada uno de los 40 eventos, que están en el material compartido; el extracto sin generalizar de la clase 1.1, que no entra a ninguna herramienta de IA; contenido de documentos de los clientes; en qué CEDI está la zona de consolidación (PEND-25); a quién reporta el jefe de bodega; consecuencias de los eventos para las certificaciones BASC y OEA; la escala de valoración y los controles; el cierre de G11 y de G22; los contactos de los clientes.

### 9.12 Entrada de LOG-TRC-03 (etapas 3 y 4, unidad 3) · Aprobación de las matrices de requisitos y segundo procedimiento del caso

| Campo | Valor |
| --- | --- |
| Estado | Aceptada |
| Fecha de aceptación | 2026-11-23 |
| La acepta | Carolina Barraza, integradora del sector |
| Curso que la propone | LOG-TRC-03 |
| Entrada | `LOG-TRC-03/diseno-instruccional/REGISTRO-CAMBIOS_entrada_LOG-TRC-03_U3_aprobacion-y-segundo-procedimiento.md` (propuesta el 2026-11-23, en las etapas 3 y 4 de la unidad 3, después de firmar el registro de C3.2B; corregida ese día con tres revisiones independientes: versiones 2 a 4, secciones «Qué cambió» de la entrada) |
| Material que describe | Parte A: `LOG-TRC-03/LOG-TRC-03_Unidad-3/para-el-equipo/01_laboratorio/resultados/C3-2/registro_aprobacion_matrices.md` (SHA-256 5ae2fa27…), del registro firmado de C3.2B (REG-LOGTRC03-C3.2-16 a -18). Parte B: el procedimiento de despacho de vehículos del CEDI 2, que LOG-TRC-03 escribe después de esta aceptación como material de A3.1, con su fila de la lista maestra y su registro de distribución (B2 de la entrada; no entran a la Biblia) |
| Revisiones independientes | Tres, en AUDITOR · Logística, cada una en una conversación nueva, el 2026-11-23: «aceptar con correcciones», «aceptar con correcciones» y «aceptar con corrección», sin hallazgos altos en la tercera (`LOG-TRC-03/diseno-instruccional/AUD-RC_U3-aprobacion-y-segundo-procedimiento_veredicto.md`, `-2.md` y `-3.md`). La primera, con la entrada, el registro de aprobación, la versión de práctica de Cordillera y la lista maestra del CEDI 2; la segunda y la tercera, además, con las cuatro matrices, el procedimiento de recepción vigente, la política 1.0 y un extracto de la ficha. Las correcciones de forma de la tercera, y la de A2, que no agrega ni cambia un hecho del caso, las revisó la integradora, según su regla (ficha de LOG-TRC-03, fila 103) |
| Cierra | La aprobación de las matrices de requisitos de los cuatro clientes en la fase 0, que la sección 4.2 nombraba sin registro, y cómo leerlas: sus propuestas y sus preguntas G no son hechos del caso. Da al caso un segundo procedimiento del CEDI 2, para la alternativa del nivel matriz de A3.1 (PE-E4-1 de LOG-TRC-03), con tres controles de seguridad de la carga que no repiten lo que cambia la versión de práctica del contrato de Cordillera (sección 4.3) |
| Decisiones de la integradora | Decisiones de la responsable de LOG-TRC-03 (ficha de producción, sección 10): P-E0-2, P-E1-6 A, P-E2-14 y P-E2-25 (aprobación de las matrices y su registro) · P-E4-13 (segundo procedimiento) y la redacción del control del sello (fila 157) · correcciones de las tres revisiones (filas 158, 159, 161 y 163) · P-E4-13 entra como decisión de la responsable del sector (fila 161) · aceptación sin cuarta revisión (fila 163) · orden del registro por aceptación: esta entrada es la 9.12 y la de la revisión por dirección pedagógica pasa a la 9.13 (decisión de la integradora, 2026-11-23) |
| Archivos que cambian | `10_biblia_caso_Logística.md` · `00_REGISTRO_CAMBIOS.md` |

| Archivo y sección | Qué cambia |
| --- | --- |
| Biblia, cabecera | La fila «Cambios integrados» suma esta entrada: «Entrada de LOG-TRC-03 (etapas 3 y 4, unidad 3), aceptada por la integradora el 2026-11-23 después de tres revisiones independientes; las correcciones de forma de la tercera las revisó la integradora (`00_REGISTRO_CAMBIOS.md`, sección 9.12): secciones 3.1, 4.1 y 4.2 y «Forma de citar»» (A5). En «Forma de citar», «REG-LOGTRC03-…» son los registros firmados de laboratorio de LOG-TRC-03 (A4) |
| Biblia, 3.1 | Fila «Ejecutivo de cuenta de Cordillera»: revisa la matriz de requisitos de Cordillera antes de su aprobación, una matriz por cliente, como dicen las filas del coordinador HSEQ y del gerente comercial; la fuente suma «LOG-TRC-03: ficha, sección 10» (A3) |
| Biblia, 4.1 | Fila nueva «Procedimiento de despacho de vehículos del CEDI 2», debajo de «Versión impresa anterior del procedimiento de recepción de contenedores del CEDI 2»: procedimiento de operación del CEDI (DOC-15, nivel Interno), sin datos de clientes, versión 1, vigente; cubre el cargue en el CEDI 2 y no cambia lo que hace el área de Transporte y despacho; tres controles (sello SL999 puesto y sin daño, alimentos y químicos de limpieza no en la misma unidad de transporte, el despacho no sale sin su guía); dueño, el gerente de CEDI, que aprobó la versión 1, y control del analista de calidad; qué no consta (B1) |
| Biblia, 4.2 | Fila «Procedimientos del corredor y matriz de requisitos de los cuatro clientes», columna «Fuente»: las cuatro matrices, versión 1.0, una por cliente, aprobadas en la fase 0 por el coordinador HSEQ y el gerente comercial, con la revisión previa del ejecutivo de cuenta de Cordillera en la de Cordillera, y su registro (A1). Bloque nuevo «Cómo leer las matrices de requisitos aprobadas en la fase 0», antes de «Canales que aprueba la política de TRC-01»: lo abierto, los roles y las escalaciones que proponen, que no son hechos del caso, y el registro de aprobación sin código, versión ni dueño (A2) |

Lo que no entra (sección «Lo que no entra» de la entrada): el contenido de cada matriz y de cada contrato; las respuestas a las preguntas G de las matrices; las decisiones de los aprobadores que el laboratorio no dio; el texto del segundo procedimiento, su manifiesto, su fila de la lista maestra y su registro de distribución, que se escriben después de esta aceptación (B2); la versión de práctica del contrato de Cordillera, que ya está en la sección 4.3 (entrada 9.9).

### 9.13 Revisión de la Biblia por dirección pedagógica

| Campo | Valor |
| --- | --- |
| Estado | Aceptada y aplicada el 2026-11-25. El número estaba reservado desde el 2026-11-19; se aplica después de la 9.14 y la 9.15 |
| Fecha de aceptación | 2026-11-25 |
| La acepta | Carolina Barraza, integradora del sector |
| Quién la propone | La responsable del sector (la redacta quien dirige LOG-TRC-03) |
| Entrada | `LOG-TRC-03/diseno-instruccional/REGISTRO-CAMBIOS_entrada_revision-direccion-pedagogica.md` (propuesta el 2026-11-19; versión 2, rehecha el 2026-11-25 contra la Biblia vigente) |
| Fuente | Aprobación de la Biblia por dirección pedagógica: la versión b2849c7e… el 2026-11-24 y la versión c216c0ff… el 2026-11-25, informadas por la responsable del sector, sin constancia aparte (LOG-TRC-03, ficha de producción, filas 219, 262, 265 y 266) |
| Revisiones independientes | Ninguna: no cambia ningún hecho del caso, solo el estado de la revisión de la Biblia. La revisó la integradora antes de aplicarla |
| Cierra | PE-7 de LOG-TRC-05 (revisión de la Biblia por dirección pedagógica). Lo cierra esa terminal en su ficha |
| Archivos que cambian | `10_biblia_caso_Logística.md` (cabecera) · `00_REGISTRO_CAMBIOS.md` |

| Archivo y sección | Qué cambia |
| --- | --- |
| Biblia, cabecera, fila «Revisada por dirección pedagógica» | «Pendiente · antes del segundo curso del sector» pasa a «Aprobada por dirección pedagógica: la versión b2849c7e… el 2026-11-24 y la versión c216c0ff… el 2026-11-25. Aprobación informada por la responsable del sector, sin constancia aparte (`00_REGISTRO_CAMBIOS.md`, sección 9.13)» |
| Biblia, cabecera, fila «Cambios integrados» | Suma al final esta entrada: «Entrada de la revisión de dirección pedagógica, aceptada por la integradora el 2026-11-25 sin revisión independiente porque no cambia ningún hecho del caso (`00_REGISTRO_CAMBIOS.md`, sección 9.13): cabecera» |
| Todos los archivos que cambian | Se escriben con fin de línea LF, como están hoy |

Nada más cambia en la Biblia; el inventario no cambia.

### 9.14 Entrada de LOG-TRC-03 (etapa 6, cierre del curso)

| Campo | Valor |
| --- | --- |
| Estado | Aceptada. Se aceptó el 2026-11-24 condicionada a la aprobación del curso por dirección pedagógica; la condición se cumplió el mismo día: dirección pedagógica aprobó el contenido del curso, informado por la responsable (LOG-TRC-03, ficha de producción, fila 244) |
| Fecha de aceptación | 2026-11-24 |
| La acepta | Carolina Barraza, integradora del sector |
| Curso que la propone | LOG-TRC-03 |
| Entrada | `LOG-TRC-03/diseno-instruccional/REGISTRO-CAMBIOS_entrada_LOG-TRC-03_E6-cierre.md` (propuesta el 2026-11-24, al cerrar el curso; versión 2, corregida ese día con la revisión independiente, sección 5 de la entrada) |
| Material que describe | Las cuatro matrices de requisitos aprobadas en la fase 0 y su registro de aprobación (REG-LOGTRC03-C2.1-05, C2.2-05, C3.2-05, C3.2-11 y C3.2-16 a -18), de los registros firmados de C2.1B y C2.2B (2026-11-20) y C3.2B (2026-11-23); la ficha comercial de LOG-TRC-03 aprobada por la responsable (`LOG-TRC-03/FICHA-COMERCIAL_LOG-TRC-03_propuesta.md`, SHA-256 2b9f546c…, sección 3) |
| Revisiones independientes | Una, en AUDITOR · Logística, en una conversación nueva con esfuerzo alto: «aceptar con correcciones», con 24 hallazgos (dos altos, en la ficha comercial) (`LOG-TRC-03/diseno-instruccional/AUD-RC_E6-cierre_veredicto.md`). La integradora decidió cada uno; H22 no se hace |
| Cierra | Las matrices aprobadas en la fase 0, que la sección 4.2 citaba solo en la carpeta de producción de LOG-TRC-03, quedan en `repositorio-caso/fase-0/`; la ficha comercial de LOG-TRC-03 vuelve a coincidir con el curso producido; el inventario, con la ficha |
| Decisiones de la integradora | LOG-TRC-03, ficha de producción, filas 234, 235 y 238: la entrega del curso se cierra con esta copia registrada y el pull request queda para después; no se copian los procedimientos ni la skill; las horas de las rutas, después; el inventario, en esta entrada; el pendiente RC-P2; divergencias 34 a 36 y el nombre «Procedimientos del corredor»; aceptación condicionada a la aprobación del curso |
| Archivos que cambian | `10_biblia_caso_Logística.md` · `fichas/LOG-TRC-03.md` · `04_fichas_cursos.md` · `INVENTARIO-Logística.md` · `00_REGISTRO_CAMBIOS.md` · nuevos: `repositorio-caso/fase-0/matriz_requisitos_Andina.md`, `matriz_requisitos_Vitalia.md`, `matriz_requisitos_Cordillera.md`, `matriz_requisitos_Altiplano.md` y `registro_aprobacion_matrices.md` |

| Archivo y sección | Qué cambia |
| --- | --- |
| Biblia, cabecera | La fila «Cambios integrados» suma esta entrada: «Entrada de LOG-TRC-03 (etapa 6, cierre del curso), aceptada por la integradora el 2026-11-24 después de una revisión independiente, condicionada a la aprobación del curso por dirección pedagógica (`00_REGISTRO_CAMBIOS.md`, sección 9.14): sección 4.2» |
| Biblia, 4.2 | Fila «Procedimientos del corredor y matriz de requisitos de los cuatro clientes», columna «Fuente»: las copias en `repositorio-caso/fase-0/` con su REG, y que de los procedimientos no hay copia, con remisión a la sección 4.1. Viñeta nueva «La segregación» en «Cómo leer las matrices de requisitos aprobadas en la fase 0»: lo que las matrices de Cordillera y de Altiplano Sur escalan al coordinador HSEQ en segregación sale de una regla del curso LOG-TRC-03 y no es un hecho del caso |
| `repositorio-caso/fase-0/` | Las cuatro matrices y el registro de aprobación, copias idénticas de los archivos del curso (huellas completas en la sección 1 de la entrada) |
| `fichas/LOG-TRC-03.md` y `04_fichas_cursos.md` | El texto de la sección 3 de la propuesta: «Procedimientos del corredor», la skill de método, quién consulta en la fase 0 del caso y el operario sin IA, la réplica en dos niveles, las herramientas, 19 h 47 min en 3 semanas, la medición sin cifra prometida, los títulos de las clases y los errores que ocurrieron en las seis clases prácticas |
| `INVENTARIO-Logística.md` | Sección 4, fila de LOG-TRC-03: horas, fase y entregable con la evidencia por nivel; la fila de la ubicación en `04_fichas_cursos.md`, con las líneas nuevas (73 a 106) |
| Registro, sección 5 («Documentos nuevos») | Cinco filas nuevas: las cuatro matrices y el registro de aprobación |
| Registro, sección 8 | RC-P2, para LOG-CED-01, LOG-CED-04, LOG-TRA-01 y LOG-UMI-03 |
| Todos los archivos que cambian | Se escriben con fin de línea LF, como están hoy |

Lo que no entra (sección 3 de la entrada): los procedimientos (el texto que existe como archivo es la revisión con el aviso de borrador; la versión 3 controlada quedó en Claude Docs) y la skill de método, que no se copian; el recálculo de las horas de las rutas en `03_rutas_por_rol.md` y en la sección 3 del inventario; el pull request (el trabajo del curso quedó en la rama principal y no en una rama del curso); el contenido de cada matriz y de cada contrato y las respuestas a sus preguntas G; la nota sobre «Versión 1 (vigente)» de la matriz de Andina (H22).

Condición (sección 4 de la entrada): cuando se cierre la lista de cierre de LOG-TRC-03, su ficha de producción registra la aprobación del curso por dirección pedagógica, informada por la responsable, y el estado de esta sección pasa a «Aceptada».

### 9.15 Entrada de LOG-TRC-03 (etapa 6) · Ficha comercial después de la prueba humana P2

| Campo | Valor |
| --- | --- |
| Estado | Aceptada y aplicada el 2026-11-25 |
| Fecha de aceptación | 2026-11-25 |
| La acepta | Carolina Barraza, integradora del sector |
| Curso que la propone | LOG-TRC-03 |
| Entrada | `LOG-TRC-03/diseno-instruccional/REGISTRO-CAMBIOS_entrada_LOG-TRC-03_E6-ficha-P2.md` (propuesta el 2026-11-25) |
| Material que describe | La prueba humana P2 del pedido de permiso de borrado de Claude Docs (`LOG-TRC-03/diseno-instruccional/P2_resultado_permiso-Claude-Docs.md`; LOG-TRC-03, ficha de producción, filas 249 a 251) |
| Revisiones independientes | Ninguna: la integradora la aplica directo porque cambia una sola frase y no toca ningún hecho del caso (LOG-TRC-03, ficha de producción, fila 258) |
| Cierra | La ficha comercial decía que el pedido de permiso de la clase 1.1 «se pregunta antes de aceptarlo». La prueba P2 mostró que, con el pedido abierto, un mensaje a Claude queda en cola y Claude no responde hasta que se decide |
| Archivos que cambian | `fichas/LOG-TRC-03.md` · `04_fichas_cursos.md` · `00_REGISTRO_CAMBIOS.md` |

| Archivo y sección | Qué cambia |
| --- | --- |
| `fichas/LOG-TRC-03.md` y `04_fichas_cursos.md`, tabla «Estructura del curso», clase 1.1, columna «Procedimiento práctico (profesor)» | «…un pedido de permiso para borrar en Claude Docs, que se pregunta antes de aceptarlo» pasa a «…que se revisa en el documento antes de aceptarlo». Nada más cambia en las dos fichas |
| Todos los archivos que cambian | Se escriben con fin de línea LF, como están hoy |

La Biblia y el inventario no cambian.

### 9.16 Entrada de LOG-TRC-05 (etapa 2, unidades 2 y 3) · Orden de retiro, contactos registrados de los clientes y evento de la fase 0

| Campo | Valor |
| --- | --- |
| Estado | Aceptada |
| Fecha de aceptación | 2026-11-26 |
| La acepta | Carolina Barraza, integradora del sector |
| Curso que la propone | LOG-TRC-05 |
| Entrada | `LOG-TRC-05/diseno-instruccional/REGISTRO-CAMBIOS_entrada_LOG-TRC-05_E2-U2-U3_material.md` (propuesta el 2026-11-25, en la etapa 2 de las unidades 2 y 3, para los laboratorios de C2.2B, C3.1B y C3.2B; corregida con tres revisiones de `revisor-coherencia-caso` y con las cuatro revisiones independientes, sección 7 de la entrada) |
| Material que describe | `LOG-TRC-05/LAB_LOG-TRC-05/3_material-compartido/orden_retiro_carga_transportista_registrado.md` (SHA-256 3db07c44…) · `LOG-TRC-05/material-del-caso/contactos_registrados_clientes.md` (SHA-256 1725dc8e…), que no es material compartido ni entra a ningún LAB · `LOG-TRC-05/material-del-caso/evento_seguridad_fase-0.md` (SHA-256 487b9f0b…), que no es material compartido y entra a un LAB solo en la clase 3.2 de TRC-05 |
| Revisiones independientes | Cuatro, en AUDITOR · Logística, cada una en una conversación nueva, el 2026-11-26: «aceptar con correcciones» (sin altos, siete medios), «aceptar con correcciones» (sin altos, siete medios y nueve bajos), «aceptar con correcciones» (sin altos, cinco medios y seis bajos) y una cuarta, acotada a comprobar las correcciones de la tercera, «no confirmado» por dos bajas de redacción de la propia entrada (`LOG-TRC-05/diseno-instruccional/AUD-RC_E2-U2-U3_veredicto.md`, `-2.md`, `-3.md` y `-4.md`). Las tres primeras, con la entrada, los tres materiales, el registro de incidentes, la política de uso de IA 1.0, los cuatro contratos vigentes que usa LOG-TRC-03 y la Biblia y el registro de cambios vigentes; la cuarta, con el veredicto 3, el diff de las correcciones y los archivos corregidos. Las correcciones de la cuarta las revisó la integradora, sin quinta revisión. La entrada fue a AUDITOR sin revisión del asesor |
| Cierra | Ningún pendiente; PEND-25 sigue abierto. Da al caso la orden de retiro de carga como tipo de documento y el transportista registrado, que pide la clase 2.2 de TRC-05; el contacto registrado de cada cliente en el anexo de contactos de su contrato, que pide la clase 3.1; y el evento de la fase 0 con el que la clase 3.2 actualiza una fila de la matriz. Entran los contactos de cada cliente y la orden de retiro de carga, que la 9.3 había dejado fuera en su «Lo que no entra», y los contactos, que también dejó fuera la 9.11 |
| Decisiones de la integradora | Decisiones de la responsable de LOG-TRC-05 (ficha de producción, sección 10): P-E2-33 y P-E2-36 (una sola entrada para el material de las unidades 2 y 3) · P-E2-37 (tablas de los tres materiales) · P-E2-38 a P-E2-40 (correcciones de las revisiones de `revisor-coherencia-caso`) · P-E2-41 y P-E2-42 (fue a AUDITOR sin revisión del asesor; correcciones de la primera revisión) · P-E2-43 y P-E2-44 (correcciones de la segunda y la tercera; cuarta revisión acotada) · P-E2-45 y P-E2-46 (correcciones de la cuarta, revisadas por la integradora, y aceptación) · P-E2-7 (supuesto mientras G11 siga abierta) |
| Archivos que cambian | `10_biblia_caso_Logística.md` · `00_REGISTRO_CAMBIOS.md` |

| Archivo y sección | Qué cambia |
| --- | --- |
| Biblia, cabecera | La fila «Cambios integrados» suma esta entrada: «Entrada de LOG-TRC-05 (etapa 2, unidades 2 y 3), aceptada por la integradora el 2026-11-26 después de cuatro revisiones independientes; las correcciones de la cuarta las revisó la integradora (`00_REGISTRO_CAMBIOS.md`, sección 9.16): secciones 3.1, 4.1, 4.3 y 8 y «Forma de citar»». En «Forma de citar», se suman la ruta de la orden de retiro como material compartido de LOG-TRC-05 y las rutas de los contactos y del evento, en `LOG-TRC-05/material-del-caso/`, que no son material compartido |
| Biblia, 3.1 | Fila «Jefe de tráfico»: tiene el número de cada transportista registrado (sección 8); la fuente suma RI-29 del registro de incidentes y P-E2-38 |
| Biblia, 4.1 | Fila «Contratos vigentes de Alimentos Cordillera, Vitalia, Distribuidora Andina y Altiplano Sur»: lo que ya consta suma la fila «Contactos registrados de los clientes». Fila nueva «Orden de retiro de carga», debajo de «Planilla de conductores y vehículos asignados a los viajes»: el tipo de documento y sus campos, sin valores; los valores de una orden real no entran a ninguna herramienta de IA y en una herramienta de IA solo entra una versión generalizada; del transportador no se escribe ni el nombre ni el número en los materiales de LOG-TRC-05; se trata como Interno, supuesto de LOG-TRC-05 mientras G11 siga abierta; el tipo de documento existe desde antes del programa y la versión generalizada, desde la fase 0. Fila nueva «Contactos registrados de los clientes», debajo de «Contrato vigente de Altiplano Sur»: el anexo de contactos de cada contrato vigente, con el contacto de operación del cliente (un buzón de un área del cliente y un teléfono, con los formatos de la sección 7.1), que los contratos vigentes que usa LOG-TRC-03 no reproducen; quién lo usa para verificar un cambio no consta; que no entren a ninguna herramienta de IA de TransAndes es un supuesto de LOG-TRC-05 mientras G11 siga abierta |
| Biblia, 4.3 | Fila nueva «Evento de seguridad de la fase 0», debajo de «Versión de práctica del contrato de Alimentos Cordillera»: el cuasi incidente EV-F0-01 en el muelle de despacho de un CEDI, con el que el profesor de TRC-05 actualiza una fila de la matriz en la clase 3.2; no forma parte del registro de los doce meses y ningún curso lo ve antes de esa clase |
| Biblia, 8 | Fila nueva «Transportista registrado», debajo de «Transportador tercero»: un transportador tercero que trabaja con TransAndes y tiene sus vehículos y sus conductores registrados con ella; no confundir con cualquier transportador tercero ni con los datos de contacto que traiga una orden de retiro o un correo a nombre del transportador |
| Todos los archivos que cambian | Se escriben con fin de línea LF, como están hoy |

Lo que no entra (sección 4 de la entrada): la matriz de ejemplo con el caso sembrado de A3.1; los eventos de la ruta alternativa de A3.1, que van en otra entrada, en la etapa 4; quién usa el contacto registrado de un cliente para verificar un cambio; en qué CEDI está la zona de consolidación (PEND-25); los nombres y los números de los transportadores terceros; valores de una orden de retiro; el anexo de contactos en los contratos vigentes que usa LOG-TRC-03, que no se tocan; requisitos de BASC y OEA; los controles y las evidencias de la matriz; el cierre de G11 y de G16; quién mantiene los contactos registrados y desde qué versión de cada contrato; quién lleva el registro de los vehículos y los conductores de cada transportista registrado, y dónde; quién recibe y revisa la orden de retiro en el muelle, y dónde queda la copia.

### 9.17 Entrada de LOG-TRC-05 (etapa 4) · Eventos de la fase 0 de Aduana, Zona franca y Última milla

| Campo | Valor |
| --- | --- |
| Estado | Aceptada |
| Fecha de aceptación | 2026-11-30 |
| La acepta | Carolina Barraza, integradora del sector |
| Curso que la propone | LOG-TRC-05 |
| Entrada | `LOG-TRC-05/diseno-instruccional/REGISTRO-CAMBIOS_entrada_LOG-TRC-05_E4-eventos-ruta-caso.md` (propuesta el 2026-11-30, en la etapa 4, para la medición de la tarea objetivo sobre el caso en A1.1 y A3.1; corregida con una revisión de `revisor-coherencia-caso` y con las revisiones independientes de la sección 7 de la entrada) |
| Material que describe | Seis archivos que no son material compartido: `LOG-TRC-05/material-del-caso/evento_seguridad_fase-0_aduana_1.md` (SHA-256 4148a4595ea841a659d3d92c89974d9f9089eb64cb91a0ddc53e9e40838f3259) · `LOG-TRC-05/material-del-caso/evento_seguridad_fase-0_aduana_2.md` (SHA-256 59938d84b9f6b4de949efc51c1c3c1c9811a01615909ffd1a77debb09325e345) · `LOG-TRC-05/material-del-caso/evento_seguridad_fase-0_zona-franca_1.md` (SHA-256 902b255f6788d94e5cf10b45405fc5e187d3415a38b372c3aa929a40800c8b38) · `LOG-TRC-05/material-del-caso/evento_seguridad_fase-0_zona-franca_2.md` (SHA-256 d3657f067aca20e85a75d9aac72c8623eb5d6639721b7dc4384ecf83d3941233) · `LOG-TRC-05/material-del-caso/evento_seguridad_fase-0_ultima-milla_1.md` (SHA-256 4c0141091e50c967863487fc1be2e322e1e277d207253b33288b6de940981b09) · `LOG-TRC-05/material-del-caso/evento_seguridad_fase-0_ultima-milla_2.md` (SHA-256 a51547f7a1e921cd800e4a17fa4f1166d5f6b49c97f07561b4fce5f78a22957d). Cada `_1` entra a un LAB solo en la actividad A1.1 de TRC-05 y cada `_2` solo en la A3.1 de TRC-05 |
| Revisiones independientes | Dos, en AUDITOR · Logística, cada una en una conversación nueva, el 2026-11-30: «aceptar con correcciones» (una alta) y una segunda, acotada a las correcciones, «aceptar con correcciones menores» (sin altos, una media). Las correcciones de la segunda, de forma, las revisó la responsable de LOG-TRC-05 sin tercera revisión, como en la 9.12 (`LOG-TRC-05/diseno-instruccional/AUD-RC_E4-eventos_veredicto.md` y `AUD-RC_E4-eventos_veredicto-2.md`) |
| Cierra | Ningún pendiente. Da al caso seis eventos de la fase 0, dos por eslabón, con los que el estudiante de TRC-05 que no tiene empresa, o cuya empresa no tiene matriz, mide sobre el caso la tarea objetivo del curso (actualizar la fila de un riesgo ante un evento). Cierra el «Lo que no entra» de la 9.16 sobre «los eventos de la ruta alternativa de A3.1» |
| Decisiones de la integradora | Decisiones de la responsable de LOG-TRC-05 (ficha de producción, sección 10): P-E2-7 (supuesto de clasificación mientras G11 siga abierta) · P-E2-36 (la actividad no repite la demostración) · P-E2-38 (los eventos usan el eslabón que eligió el estudiante) · TRC05-DD-49 (A2.1 trabaja el mismo eslabón que A1.1) · P-E2-77 (material nuevo por eslabón, con revisión de AUDITOR antes del LAB) · P-E2-78 (sin fila de ejemplo; dos eventos por eslabón, de tipos con eventos en ese eslabón, sin cambio fraudulento) · P-E2-79 (un archivo por evento) · P-E2-80 (los eventos que repiten uno del registro quedan así) · P-E2-81 (EV-F0-04 con «varios clientes») · P-E2-82 (la entrada va a AUDITOR antes de subir nada a un LAB) · P-E2-83 (correcciones de la primera revisión) · P-E2-84 (correcciones de la segunda, sin tercera revisión) |
| Archivos que cambian | `10_biblia_caso_Logística.md` · `00_REGISTRO_CAMBIOS.md` |

| Archivo y sección | Qué cambia |
| --- | --- |
| Biblia, cabecera | La fila «Cambios integrados» suma esta entrada: «Entrada de LOG-TRC-05 (etapa 4), aceptada por la integradora el 2026-11-30 después de dos revisiones independientes (`00_REGISTRO_CAMBIOS.md`, sección 9.17): sección 4.3 y «Forma de citar»». En «Forma de citar» se suman seis frases, una por archivo de evento, con su ruta completa; cada `_1` entra a un LAB solo en la A1.1 de TRC-05 y cada `_2` solo en la A3.1 de TRC-05 |
| Biblia, 4.3 | Fila nueva «Eventos de seguridad de la fase 0 de Aduana, Zona franca y Última milla», debajo de «Evento de seguridad de la fase 0»: los seis eventos, dos por eslabón, con su cadena de reporte; cuatro cuasi incidentes y dos incidentes; en EV-F0-03, como en RI-12, sigue abierto si el acceso a información de un cliente es también un incidente de la política 1.0 (G22 y G15); no forman parte del registro de los doce meses; el mismo supuesto de clasificación que el evento de la fase 0; cada uno sube a un laboratorio solo en su actividad |
| Todos los archivos que cambian | Se escriben con fin de línea LF, como están hoy |

Lo que no entra (sección 4 de la entrada): una fila de ejemplo de la matriz; los controles y las evidencias de la matriz, que entran al cerrar el curso; requisitos de BASC y de OEA y sus REQ-nn; la matriz de ejemplo con el caso sembrado de A3.1; eventos de cambio fraudulento de dirección de entrega o de cuenta bancaria; los clientes de la zona franca.

### 9.18 Entrada de LOG-TRC-05 (etapa 6, cierre del curso) · Matriz de riesgos de seguridad del corredor

| Campo | Valor |
| --- | --- |
| Estado | Aceptada y aplicada el 2026-12-10 |
| Fecha de aceptación | 2026-12-10 |
| La acepta | Carolina Barraza, integradora del sector |
| Curso que la propone | LOG-TRC-05 |
| Entrada | `LOG-TRC-05/diseno-instruccional/REGISTRO-CAMBIOS_entrada_LOG-TRC-05_E6-cierre.md` (propuesta el 2026-12-10, al cerrar el curso, después de la autorización de publicación de dirección pedagógica del 2026-12-09; versión 3, corregida con las dos revisiones independientes) |
| Material que describe | La matriz de riesgos de seguridad del corredor, versión 1.0, aprobada sin cambios por el coordinador HSEQ en la clase 3.2 de TRC-05 (REG-LOGTRC05-C3.2-04): el entregable del laboratorio de C3.2B de LOG-TRC-05, `LOG-TRC-05/LOG-TRC-05_Unidad-3/para-el-equipo/01_laboratorio/resultados/C3-2/matriz_riesgos_corredor_C3-2.md` (REG-LOGTRC05-C3.2-05; SHA-256 d9386172a61393ff2b42f6e6175430a4111791f88ef4acd5057c9c7974f2bdbb). Copiada sin cambios como `repositorio-caso/fase-0/matriz_riesgos_seguridad_corredor_v1-0.md`, con la misma huella |
| Revisiones independientes | Dos, en AUDITOR · Logística, cada una en una conversación nueva, el 2026-12-10: «aceptar con correcciones» (sin altos, 10 medios y 6 bajos) y una segunda, acotada a las correcciones, «aceptar con correcciones» (sin altos, 3 medios y 5 bajos). Las correcciones de la segunda, de redacción, las revisó la integradora sin tercera revisión, como en la 9.12 y la 9.17 (`LOG-TRC-05/diseno-instruccional/AUD-RC_E6-cierre_veredicto.md` y `AUD-RC_E6-cierre_veredicto-2.md`) |
| Cierra | La matriz aprobada en la fase 0, que la Biblia 4.2 citaba solo por `01`, queda en `repositorio-caso/fase-0/`, donde la leen los cursos siguientes. Cierra lo que la 9.17 dejó en «Lo que no entra» («los controles y las evidencias de la matriz, que entran al cerrar el curso»; la 9.16 dice «los controles y las evidencias de la matriz») y lo que la 9.3 dejó para este cierre: «la verificación por un canal conocido, incluida la de los cambios de cuenta bancaria, que entra al caso con la matriz de TRC-05 al cerrar el curso». Entra como control en brecha, no como práctica vigente |
| Decisiones de la integradora | Decisiones de la ficha de producción de LOG-TRC-05: TRC05-DD-13 (el entregable entra por el registro de cambios como `matriz_riesgos_seguridad_corredor_v1-0.md`, como la política 1.0) · P-E2-241 (autorización de publicación de dirección pedagógica, 2026-12-09) · P-E2-245 (preparar esta entrada con su revisión en AUDITOR) · P-E2-246 (repetir la revisión después de un encargo dañado) · P-E2-247 (el coordinador HSEQ aprueba la matriz, en 3.1; la copia, con el supuesto de clasificación del registro; la verificación por un canal conocido, como control en brecha; pendiente RC-P3) · P-E2-248 (segunda revisión, acotada) · P-E2-249 (la copia no hereda la condición del archivo del evento de la fase 0; correcciones sin tercera revisión) · P-E2-250 (aceptación y aplicación) |
| Archivos que cambian | `repositorio-caso/fase-0/matriz_riesgos_seguridad_corredor_v1-0.md` (nuevo) · `10_biblia_caso_Logística.md` · `00_REGISTRO_CAMBIOS.md` |

| Archivo y sección | Qué cambia |
| --- | --- |
| Biblia, cabecera | La fila «Cambios integrados» suma esta entrada: «Entrada de LOG-TRC-05 (etapa 6, cierre del curso), aceptada por la integradora el 2026-12-10 después de dos revisiones independientes (`00_REGISTRO_CAMBIOS.md`, sección 9.18): secciones 3.1 y 4.2 y «Forma de citar»» |
| Biblia, «Forma de citar» | Suma «REG-LOGTRC05-…», los registros firmados de laboratorio de LOG-TRC-05 |
| Biblia, 3.1, fila «Coordinador HSEQ» | «Desde TRC-05 (fase 0), aprueba la matriz de riesgos de seguridad del corredor (sección 4.2)»; en «Fuente», REG-LOGTRC05-C3.2-04 |
| Biblia, 4.2, fila «Matriz de riesgos de seguridad del corredor» | La columna «Fuente» cita la copia de `repositorio-caso/fase-0/`, el REG del entregable y el de la aprobación, y remite a «Cómo leerla» |
| Biblia, 4.2 | Párrafo nuevo «Cómo leer la matriz de riesgos de seguridad aprobada en la fase 0», después del de las matrices de requisitos: lo aprobado y la fila vigente de R-06; la «Brecha» como estado del control, no como vigencia de una regla; lo abierto; las marcas; los roles; la verificación por un canal conocido como control en brecha; los riesgos del uso de la IA; lo que la matriz cita; el aviso; y la clasificación, con el supuesto del registro mientras G11 siga abierta, sin la condición del archivo del evento de la fase 0 |
| Registro de cambios, sección 5 | Fila nueva de `repositorio-caso/fase-0/matriz_riesgos_seguridad_corredor_v1-0.md` |
| Registro de cambios, sección 8 | Pendiente nuevo RC-P3, para LOG-TCT-01, LOG-CED-04, LOG-CAR-02 y LOG-COM-03 |
| Todos los archivos que cambian | Se escriben con fin de línea LF, como están hoy |

Lo que no entra (sección 4 de la entrada): las matrices de C1.1B a C3.1B, los registros y las respuestas del laboratorio; la copia de la matriz que usa la actividad A3.1 (`matriz_profesor_corredor_aprobada.md`); cambios al contenido de la matriz (título, presentación, filas, preguntas abiertas o controles); `04_fichas_cursos.md` y la fila de LOG-TRC-05 en `INVENTARIO-Logística.md`, que quedan para decisión de la integradora (la ficha comercial ya se actualizó el 2026-12-10); requisitos de BASC y de OEA; el cierre de G11 y de G16.

### 9.19 Entrada de LOG-TRC-05 (etapa 6) · Ficha comercial en `04_fichas_cursos.md` e inventario

| Campo | Valor |
| --- | --- |
| Estado | Aceptada y aplicada el 2026-12-10 |
| Fecha de aceptación | 2026-12-10 |
| La acepta | Carolina Barraza, integradora del sector |
| Curso que la propone | LOG-TRC-05 |
| Entrada | `LOG-TRC-05/diseno-instruccional/REGISTRO-CAMBIOS_entrada_LOG-TRC-05_E6-fichas.md` (propuesta el 2026-12-10, al cerrar el curso; versión 2, corregida ese día con la revisión independiente y tres precisiones de quien dirige, sección 4 de la entrada) |
| Material que describe | La ficha comercial de LOG-TRC-05 aprobada por la responsable y copiada a `fichas/LOG-TRC-05.md` el 2026-12-10 (LOG-TRC-05, ficha de producción, P-E2-243), con sus 16 divergencias y lo que pasó en la ejecución de cada clase práctica |
| Revisiones independientes | Una, en AUDITOR · Logística, en una conversación nueva con esfuerzo alto, el 2026-12-10: «aceptar con correcciones», sin altos, con 3 medios y 4 bajos. La respuesta la leyó la integradora en la página, porque el navegador bloqueó un tramo al guardarla (LOG-TRC-05, ficha de producción, incidente (r)). Las correcciones las revisó la integradora, sin segunda revisión, como en la 9.3 |
| Cierra | Lo que la 9.18 dejó en «Lo que no entra»: `04_fichas_cursos.md` y la fila de LOG-TRC-05 en `INVENTARIO-Logística.md`. La sección de LOG-TRC-05 de `04_fichas_cursos.md` y su fila del inventario vuelven a coincidir con la ficha comercial; la tabla de ubicación del inventario vuelve a dar las líneas reales de cada ficha, desfasadas desde la 9.14 |
| Decisiones de la integradora | Decisiones de la ficha de producción de LOG-TRC-05: P-E2-243 (la ficha comercial nueva, con la tabla final de cambios) · P-E2-251 (esta entrada, como la 9.14, con su revisión en AUDITOR) · P-E2-252 (la sección de `04_fichas_cursos.md`, sin la tabla «Cambios respecto de la versión comercial»; las 44 filas de ubicación desfasadas que no son de LOG-TRC-05, corregidas aquí) · P-E2-253 y P-E2-254 (la integradora lee la revisión y decide sus correcciones) · P-E2-255 (versión 2 con tres precisiones de quien dirige) · P-E2-256 (aceptación y aplicación) |
| Archivos que cambian | `fichas/LOG-TRC-05.md` (cambió el 2026-12-10, P-E2-243; se registra aquí) · `04_fichas_cursos.md` · `INVENTARIO-Logística.md` · `00_REGISTRO_CAMBIOS.md` |

| Archivo y sección | Qué cambia |
| --- | --- |
| `fichas/LOG-TRC-05.md` | Ya cambió el 2026-12-10, con la ficha comercial aprobada por la responsable (P-E2-243). Antes: SHA-256 9c92b3981efe74295c902459975b4d3f00f67c41cb082bb47bc3eb2cbbee705a, que queda como `fichas/LOG-TRC-05-descartado_P-E2-243.md`, sin borrar. Después: SHA-256 5a9ebf92a49b5c4618696d9ba3a3bab63d2d57d0f7704465a1760317e28ea4b5. Esta entrada no lo cambia de nuevo |
| `04_fichas_cursos.md`, sección de LOG-TRC-05 (líneas 140 a 171) | Las líneas 1 a 32 de `fichas/LOG-TRC-05.md`: la ficha y la «Estructura del curso», sin la tabla «Cambios respecto de la versión comercial». Ninguna sección se mueve |
| `INVENTARIO-Logística.md`, cabecera | «`04_fichas_cursos` (1628 líneas)» pasa a «(1630 líneas)» |
| `INVENTARIO-Logística.md`, sección 4, fila de LOG-TRC-05 | «Horas»: «15 h 14 min (914 min: 3 unidades en 3 semanas), más la subida de archivos». «Entregable», la evidencia: «la matriz, calificada por un docente de Edutin Academy; en el caso, la aprueba el coordinador HSEQ.» |
| `INVENTARIO-Logística.md`, sección 4, párrafo «Comprobaciones de estructura» | Suma la excepción de LOG-TRC-05: 12 clases y 6 filas, 914 min que no salen de multiplicar clases por horas, la tabla sin «Evidencia final» y tres celdas de actividad con «—» |
| `INVENTARIO-Logística.md`, sección 6, tabla de ubicación | Las 45 filas de LOG-TRC-04 a LOG-TIC-04 suman 2 a sus dos números, que son las líneas reales de cada ficha |
| Todos los archivos que cambian | Se escriben con fin de línea LF, como están hoy |

La Biblia y la sección 5 de este registro no cambian.

Lo que no entra (sección 3 de la entrada): la tabla de cambios de la ficha comercial, que queda solo en `fichas/LOG-TRC-05.md`, por lo que esa sección de `04_fichas_cursos.md` no es idéntica a su ficha; las otras 12 secciones de `04_fichas_cursos.md` que no son iguales a su ficha (12 de las 13 fichas que cambiaron en A1; LOG-TRC-03 se igualó en la 9.4); la convención de la línea 13 del inventario; LOG-TRC-01 y LOG-TRC-03, que tampoco cumplen el párrafo «Comprobaciones de estructura» desde la 9.2 y la 9.14; las 283 líneas de `01_principios`, que la cabecera del inventario da como 282; el recálculo de las horas de las rutas que incluyen LOG-TRC-05; el público («Capa») de la sección 1 del inventario; las menciones de LOG-TRC-05 en las fichas de otros cursos.

### 9.20 Entrada de LOG-TRC-04 (antes de la etapa 2) · Geografía ficticia del caso

| Campo | Valor |
| --- | --- |
| Estado | Aceptada y aplicada el 2026-12-10 |
| Fecha de aceptación | 2026-12-10 |
| La acepta | Carolina Barraza, integradora del sector |
| Curso que la propone | LOG-TRC-04 |
| Entrada | `LOG-TRC-04/diseno-instruccional/REGISTRO-CAMBIOS_entrada_LOG-TRC-04_PEND-11_borrador.md` (propuesta el 2026-12-10, antes de la etapa 2; versión 5, corregida con las dos revisiones independientes) |
| Revisiones independientes | Dos, en AUDITOR · Logística, cada una en una conversación nueva con esfuerzo alto, el 2026-12-10: la primera, «aceptar con correcciones», sin altos, con 12 medios y 8 bajos; la segunda, acotada a comprobar las correcciones de la primera, «confirmado», con 8 observaciones bajas (`LOG-TRC-04/diseno-instruccional/AUD-RC_PEND-11_respuesta.md` y `…_respuesta-2.md`). Las correcciones de la segunda las revisó la integradora, sin tercera revisión |
| Cierra | PEND-11: los nombres ficticios del puerto, la zona franca, la ciudad del CEDI 1 y del CEDI 2, sus barrios y los tramos entre ellos, y el formato de las coordenadas sintéticas (Biblia 7.4). El tercer CEDI queda fuera (PEND-12) |
| Decisiones de la integradora | Decisiones de la ficha de producción de LOG-TRC-04: P-E0-10 (lo que el curso fije y la Biblia no tenga entra por el registro de cambios) · TRC04-DD-10 · P-P4-8 a P-P4-14 (G1 a G7 y las coordenadas) · P-P4-25 (el tercer CEDI) · P-P4-26 (el número) · P-P4-27 (su comprobación en git) · P-P5-7 (comprobación en la DIVIPOLA) · P-P5-9 (correcciones de la revisión) |
| Archivos que cambian | `10_biblia_caso_Logística.md` · `00_REGISTRO_CAMBIOS.md` |

| Archivo y sección | Qué cambia |
| --- | --- |
| Biblia, cabecera | La fila «Cambios integrados» suma esta entrada |
| Biblia, «Forma de citar» | Suma «LOG-TRC-04: P-Pp-n» y «TRC04-DD-nn», decisiones de la ficha de producción de LOG-TRC-04 |
| Biblia, 7, párrafo «La geografía es ficticia» | Remite a la 7.4; un lugar nuevo lo propone el curso que lo necesita, por el registro de cambios |
| Biblia, 7.1, fila «Coordenadas y ubicación» | El formato de la 7.4 y su ejemplo, en lugar de «Pendiente del formato que fije A4» |
| Biblia, 7.4 (nueva) | La geografía del caso: Puerto Almareda, la Zona Franca de Almareda, Valdoria (CEDI 1 y CEDI 2), seis barrios de Valdoria, cinco tramos y la cuadrícula de coordenadas sintéticas, con la comprobación en la DIVIPOLA y su corte. Fuente de la comprobación: DANE, «DIVIPOLA - Códigos cabeceras - Centros poblados» (www.datos.gov.co, conjunto xaxy-8nri, corte al 30 de diciembre de 2024); copia en `LOG-TRC-04/diseno-instruccional/fuentes-PEND-11/DIVIPOLA_centros-poblados_datos-gov-co_xaxy-8nri_corte-2024-12-30.csv`, SHA-256 3c738940ffab3fe90374909c4e63d0f0a5e40e3bc8f770b37a435c8a9c44ce14, que no entra al sector |
| Biblia, 9, fila PEND-11 | Cerrado por esta entrada; «Quién decide» pasa a «—», como en los demás pendientes cerrados |
| Todos los archivos que cambian | Se escriben con fin de línea LF, como están hoy |

Lo que no entra (sección 6 de la entrada): el tercer CEDI, su ciudad y sus barrios (PEND-12); las distancias por carretera y los tiempos de viaje; la mina o planta de Altiplano Sur, las plantas de Alimentos Cordillera y de Vitalia y los países de destino; el tramo de exportación y desde qué CEDI se exporta; dónde está la aduana; las dos regiones de cobro contra entrega; los nombres de calles y los números de las direcciones; las coordenadas de cada punto, la orientación de los ejes y los valores negativos; los códigos de tramo; la comprobación de prefijos (PEND-9); RC-P4.

### 9.21 Entrada de LOG-TRC-04 (antes de la etapa 2) · Prefijo TA-999- y dígito de control del contenedor (PEND-9, en parte)

| Campo | Valor |
| --- | --- |
| Estado | Aceptada y aplicada el 2026-12-10 |
| Fecha de aceptación | 2026-12-10 |
| La acepta | Carolina Barraza, integradora del sector |
| Curso que la propone | LOG-TRC-04 |
| Entrada | `LOG-TRC-04/diseno-instruccional/REGISTRO-CAMBIOS_entrada_LOG-TRC-04_PEND-9_borrador.md` (propuesta el 2026-12-10, antes de la etapa 2; versión 3, corregida con la revisión independiente) |
| Material que describe | Ninguno. La fuente de la comprobación es el Ministerio de Transporte, «Guía de Manifiesto (RNDC)», versión 07, 02 de septiembre de 2026; su copia queda en `LOG-TRC-04/diseno-instruccional/fuentes-PEND-9/` (SHA-256 8c48a120c74eb88cbd52bcaeb0f9dec6818ab2fb34e120925f84627ab083d6a8) y no entra al sector |
| Revisiones independientes | Una, en AUDITOR · Logística, en una conversación nueva con esfuerzo alto, el 2026-12-10: «aceptar con correcciones», sin altos, con 5 medios y 8 bajos. Las correcciones de la primera las revisó la integradora, sin segunda revisión |
| Cierra | Ningún pendiente: PEND-9 sigue abierto para ZZ, SL999, TAL999 y la comprobación de ZZZU como código de propietario |
| Decisiones de la integradora | Decisiones de la ficha de producción de LOG-TRC-04: P-E0-10 · P-P5-1 a P-P5-6 (alcance, lo que queda abierto, dígito de control, sin consultas al RUNT, TA-999- y el número) · P-P5-8 (guardar la guía) · P-P5-9 (correcciones de la revisión) · P-P5-10 (la integradora revisa las correcciones, sin segunda revisión) |
| Archivos que cambian | `10_biblia_caso_Logística.md` · `00_REGISTRO_CAMBIOS.md` |

| Archivo y sección | Qué cambia |
| --- | --- |
| Biblia, cabecera | La fila «Cambios integrados» suma esta entrada |
| Biblia, 7.1, párrafo de entrada | Para TA-999- no hay registro oficial donde comprobarlo; el dígito de control del contenedor de ejemplo está verificado; los demás prefijos siguen en PEND-9 |
| Biblia, 7.1, fila «Remesa, manifiesto, guía y número de pedido» | «Fuente»: sin registro oficial; los numera cada empresa, con la guía del RNDC y el riesgo que queda |
| Biblia, 7.1, fila «Contenedor» | «Fuente»: dígito de control verificado con la norma ISO 6346 (suma 2042, dígito 7) |
| Biblia, 9, fila PEND-9 | Sigue abierto, con lo que queda y lo comprobado |
| Todos los archivos que cambian | Se escriben con fin de línea LF, como están hoy |

Lo que no entra (sección 6 de la entrada): ZZ, SL999, TAL999 y la comprobación de ZZZU como código de propietario (PEND-9, abierto); el prefijo del AWB (PEND-8); los rangos de la regla común, la identificación tributaria y la licencia de conducción con 999; prefijos nuevos; RC-P4. No se consultaron placas en el RUNT, registros de contenedores, sellos ni transportistas, ni el proceso de expedición de remesas del RNDC.

### 9.22 Entrada de LOG-TRC-04 (etapa 2, unidad 1) · Año de pedidos del corredor: tramos que faltan y hechos que fija la base

| Campo | Valor |
| --- | --- |
| Estado | Aceptada y aplicada el 2026-12-11 |
| Fecha de aceptación | 2026-12-11 |
| La acepta | Carolina Barraza, integradora del sector |
| Curso que la propone | LOG-TRC-04 |
| Entrada | `LOG-TRC-04/diseno-instruccional/REGISTRO-CAMBIOS_entrada_LOG-TRC-04_base-del-ano_borrador.md` (propuesta el 2026-12-10, etapa 2, unidad 1; versión 5, corregida con las dos revisiones independientes, con el agregado de la aceptación: «y no se muestra a ningún cliente») |
| Material que describe | La base versión 4. Clases B, en `LOG-TRC-04/LAB_LOG-TRC-04/3_material-compartido/`: `pedidos.csv` (SHA-256 56ee4c750945bf50f6af2cf899fb2ab956bf5fa9820319c4c7affec94b1520d7), `tiempos_por_eslabon.csv` (5d690e8435f0160b301b6fc1c8d1ebf1e4dd3c0b473e3ed9063261a6c18bacd2) y `novedades.csv` (c28da79bb9f73adb500c4410230f20911915e30cb4368b2c24d21d218d1bd9d1). Meses reservados, en `LOG-TRC-04/meses-reservados/`: `pedidos_meses-reservados.csv` (0518e71e8f0c9029c7856186a311a39cfbd2480fb553f0571932abe48d1415a5), `tiempos_por_eslabon_meses-reservados.csv` (ea03632e0d826d50c9be5d36392d7eff4ea0cc2abe0377bb22bbba25c9cacd2d) y `novedades_meses-reservados.csv` (a8ba752e37666542069612f9d9c88b5e61b97de3a9716c19b9525296e69a719d). La causa real de cada pedido no está en el material, no entra al sector ni a ninguna herramienta de IA |
| Revisiones independientes | Dos, en AUDITOR · Logística, cada una en una conversación nueva con esfuerzo alto. La primera, el 2026-12-10: «No aceptar todavía», con un alto, doce medios y el resto bajos. La segunda, el 2026-12-11, acotada a comprobar las correcciones de la primera: «no confirmado», con todos los hallazgos de la primera corregidos, las cifras de los nueve meses recalculadas iguales, cuatro hallazgos bajos de registro y una nota de redondeo (`LOG-TRC-04/diseno-instruccional/AUD-RC_9-22_respuesta.md` y `…_respuesta-2.md`). Las correcciones de la segunda y el cambio de redondeo las revisó la integradora, sin tercera revisión. Antes, el agente revisor-coherencia-caso, que no es una revisión de AUDITOR |
| Cierra | Ningún pendiente de la Biblia, sección 9. Fija lo que la 9.20 dejó fuera (el tramo de exportación y desde qué CEDI se exporta) y dos filas de la ficha de producción de LOG-TRC-04, sección 10.5: el año de pedidos como material compartido, con su ruta y su forma de citar, y el supuesto de clasificación de la base |
| Decisiones de la integradora | Decisiones de la ficha de producción de LOG-TRC-04: P-E0-3, corregida por P-E0-15 (supuesto de clasificación) · P-E0-10 · TRC04-DD-10 · TRC04-DD-17 a TRC04-DD-21 · P-E2-5 a P-E2-8 · P-E2-12 a P-E2-14 · P-E2-16 a P-E2-18 · P-E2-20 (meses reservados) · P-E2-24 · P-E2-26 (control 1) · P-E2-28 (solo lo que se puede recalcular) · P-E2-29 a P-E2-38 · P-E2-48 (correcciones de la segunda revisión y redondeo) · P-E2-49 (regla de OTIF y RC-P6) · P-E2-50 (aceptación) |
| Archivos que cambian | `10_biblia_caso_Logística.md` · `00_REGISTRO_CAMBIOS.md` |

| Archivo y sección | Qué cambia |
| --- | --- |
| Biblia, cabecera | La fila «Cambios integrados» suma esta entrada |
| Biblia, «Forma de citar» | Suma «LOG-TRC-04: P-Ee-n», decisiones de la ficha de producción de LOG-TRC-04, y la ruta de «LOG-TRC-04: año de pedidos del corredor (material compartido)» y de sus meses reservados |
| Biblia, 4.3, fila nueva «Año de pedidos, tiempos por eslabón y novedades del corredor» | El material compartido de LOG-TRC-04: sus tres archivos y sus columnas, las etiquetas de los clientes frente a las del registro de incidentes, los recorridos y los hechos que fija, cada uno con la regla para recalcularlo sobre los archivos. La regla de OTIF es la de la base de LOG-TRC-04, y la confirma o la cambia LOG-TRC-02 (RC-P6). Lleva el supuesto de clasificación mientras G11 siga abierta |
| Biblia, 7.4, fila «Tramos» | Suma los tramos CEDI 1 – Puerto Almareda y Origen del concentrado – Puerto Almareda; el nombre y el lugar del origen no constan |
| Registro, 8 | RC-P5 (qué meses usan LOG-TCT-03, LOG-UMI-02 y LOG-ADM-01) y RC-P6 (la definición interna unificada del OTIF del corredor, para la etapa 0 de LOG-TRC-02) |
| Todos los archivos que cambian | Se escriben con fin de línea LF, como están hoy |

Lo que no entra (sección 5 de la entrada): qué parte de los atrasos y faltantes nace en cada eslabón, que fija el registro firmado del laboratorio; el nombre y el lugar del origen del concentrado, las plantas de Cordillera y de Vitalia y los países de destino; dónde está la aduana; un código para los tenderos; el tercer CEDI (PEND-12); montos, tarifas y costos (PEND-10); las distancias y los tiempos de viaje como hechos del caso; la hora de entrega de Vitalia; el acompañamiento de seguridad; la hora de cierre de cada buque; los demás eventos del registro de incidentes que tocan pedidos y RI-22; la función del agente de servicio al cliente; qué meses usan LOG-TCT-03, LOG-UMI-02 y LOG-ADM-01 (RC-P5). Tampoco hace RC-P4, que sigue abierto.

### 9.23 Entrada de LOG-TRC-04 (etapa 6) · Horas del curso y actividad final en dos partes

| Campo | Valor |
| --- | --- |
| Estado | Aceptada y aplicada el 2026-12-18 |
| Fecha de aceptación | 2026-12-18 |
| La acepta | Carolina Barraza, integradora del sector |
| Curso que la propone | LOG-TRC-04 |
| Entrada | `LOG-TRC-04/diseno-instruccional/REGISTRO-CAMBIOS_entrada_LOG-TRC-04_horas_borrador.md` (pedida el 2026-12-17, etapa 4, con la 9.19 como modelo; versión 5, corregida con las dos revisiones independientes y con la aprobación de dirección pedagógica). Las dos preguntas de su sección 4 las respondió la integradora al aceptarla: los 774 min se corrigen con una entrada nueva si la prueba humana los cambia, y la entrada se aplica sola, ahora |
| Material que describe | La división de la actividad final en A3.1 (75 min, 18 puntos; desviación de «ninguna pieza supera 60 min», P-E2-672 y P-E2-678) y A3.2 (50 min, 12 puntos; P-E2-684 y P-E2-730), y las duraciones de C3.2A (20 min) y C3.2B (70 min) (P-E2-709 y P-E2-731). El curso pasa de 709 a 774 min (12 h 54 min): 170 de clases A, 370 de clases B, 225 de actividades y 9 de videos. Dirección pedagógica (Amparo) aprobó los 774 min el 2026-12-17, por chat (P-E2-775) |
| Revisiones independientes | Dos, en AUDITOR · Logística, cada una en una conversación nueva con esfuerzo alto, el 2026-12-17. La primera: «aceptar con correcciones», sin altos, con 4 medios, 8 bajos y 3 sin severidad. La segunda, acotada a comprobar las correcciones: «aceptar con correcciones», con 2 medios y 3 bajos nuevos (`LOG-TRC-04/diseno-instruccional/AUD-RC_9-23_respuesta.md` y `…_respuesta-2.md`). Las correcciones de las dos las hizo quien dirige y las revisó la integradora, sin tercera revisión |
| Cierra | Ningún pendiente anterior. Abre RC-P7 (sección 8) |
| Decisiones de la integradora | Decisiones de la ficha de producción de LOG-TRC-04: P-E0-11 · P-E1-4 (los 709 min que cambia) · P-E2-289 · P-E2-642 (la actividad final en dos partes y esta entrada) · P-E2-672 y P-E2-678 (A3.1 en 75 min) · P-E2-684 y P-E2-730 (A3.2 en 50 min; el curso en 774) · P-E2-693, P-E2-694, P-E2-697 y P-E2-698 (aceptaciones anteriores de dirección pedagógica) · P-E2-709 y P-E2-731 (C3.2A en 20 min y C3.2B en 70) · P-E2-712 · P-E2-724 · P-E2-736 · P-E2-742 · P-E2-743 a P-E2-749 (las dos revisiones y las versiones 3 y 4) · P-E2-775 (dirección pedagógica aprobó los 774 min) · P-E2-776 (versión 5) · P-E2-806 (aceptación y aplicación, con las respuestas a la sección 4) |
| Archivos que cambian | `fichas/LOG-TRC-04.md` · `04_fichas_cursos.md` · `INVENTARIO-Logística.md` · `00_REGISTRO_CAMBIOS.md` |

| Archivo y sección | Qué cambia |
| --- | --- |
| `fichas/LOG-TRC-04.md`, línea 19, y `04_fichas_cursos.md`, línea 126, «Diseño instruccional» | «12 h en 3 semanas, en 6 clases de 2 horas, con coordinadores…» pasa a «12 h 54 min (774 min) en 3 semanas, en 6 clases de 1 hora y media, con sus actividades y 9 min de videos, con coordinadores…». El resto de la línea no cambia |
| `fichas/LOG-TRC-04.md`, línea 31, y `04_fichas_cursos.md`, línea 138, columna «Actividad» de la clase 3.2 | «**El análisis de su área.** El estudiante presenta su análisis.» pasa a «**El análisis de su área, en dos actividades.** En la primera, el estudiante formula su pregunta, prepara la base, calcula el OTIF y construye el Pareto con su escala. En la segunda, redacta tres conclusiones, las propone a quien decide y mide su tiempo.» La evidencia no cambia |
| `INVENTARIO-Logística.md`, sección 4, fila de LOG-TRC-04, «Horas» | «12 h (6 clases de 2 h en 3 semanas)» pasa a «12 h 54 min (774 min: 3 unidades en 3 semanas)» |
| `INVENTARIO-Logística.md`, sección 4, párrafo «Comprobaciones de estructura» | Suma la excepción de LOG-TRC-04: sus 774 min no salen de multiplicar clases por horas |
| Registro, 8 | RC-P7 (las horas de las quince rutas que incluyen LOG-TRC-04) |
| Todos los archivos que cambian | Se escriben con fin de línea LF, como están hoy |

Ninguna línea se suma ni se quita en las fichas: `04_fichas_cursos.md` sigue con 1630 líneas y la tabla de ubicación del inventario no cambia. La Biblia no cambia.

Lo que no entra (sección 3 de la entrada): las otras divergencias con la ficha comercial (1 y 3 a 12 de la ficha de producción de LOG-TRC-04), entre ellas «tres acciones aprobadas» y la actividad por clase, que entran al publicar; el recálculo de las horas de las rutas (RC-P7); RC-P4, que sigue abierto. Si la prueba humana cambia los minutos de A3.1 o A3.2, los 774 min se corrigen con una entrada nueva.

### 9.24 Entrada de LOG-TRC-04 (etapa 6, cierre del curso) · Análisis del corredor y registro del comité simulado

| Campo | Valor |
| --- | --- |
| Estado | Aceptada y aplicada el 2026-12-18 |
| Fecha de aceptación | 2026-12-18 |
| La acepta | Carolina Barraza, integradora del sector |
| Curso que la propone | LOG-TRC-04 |
| Entrada | `LOG-TRC-04/diseno-instruccional/REGISTRO-CAMBIOS_entrada_LOG-TRC-04_E6-cierre_borrador.md` (propuesta el 2026-12-18, al cerrar el curso, después de la autorización de publicación del 2026-12-18; versión 4, corregida con las dos revisiones independientes y las decisiones de la integradora; huella d25e0023…) |
| Material que describe | Los dos entregables de la unidad 3 del laboratorio de LOG-TRC-04: las conclusiones del análisis del corredor, de C3.1B (`LOG-TRC-04/LOG-TRC-04_Unidad-3/para-el-equipo/01_laboratorio/registros/C3-1/conclusiones_C3-1.md`, REG-LOGTRC04-C3.1-05; SHA-256 edd9d2114acad1da0dad57c652ea66bcf5bf75a0e5767116addd3da2f1e17ba9), y el registro del comité simulado, de C3.2B (`…/C3-2/registro_comite_C3-2.md`, REG-LOGTRC04-C3.2-06; SHA-256 45de2b1745573f7a298a0bec74382f0baa5291262dfd2382309369eb5d1e785a). Copiados sin cambios como `repositorio-caso/fase-0/analisis_pedidos_corredor.md` y `registro_aprobacion_acciones_corredor.md`, con la misma huella |
| Revisiones independientes | Dos, en AUDITOR · Logística, cada una en una conversación nueva, el 2026-12-18, junto con la 9.25: «aceptar con correcciones» (sin altos y con 7 medios) y una segunda, acotada a las correcciones, «aceptar» (con tres bajos). Los tres bajos los corrigió quien dirige y los revisó la integradora, sin tercera revisión (`LOG-TRC-04/diseno-instruccional/AUD-RC_E6-cierre-fichas_respuesta.md` y `AUD-RC_E6-cierre-fichas_respuesta-acotada.md`) |
| Cierra | El análisis del corredor, que la Biblia 4.2 citaba solo por `01`, queda en `repositorio-caso/fase-0/`, como los entregables de TRC-01, TRC-03 y TRC-05 (TRC04-DD-27). La precisión de la regla de la fecha que cuenta, que la ficha de producción de LOG-TRC-04 dejaba para esta entrada, no entra en la Biblia: pasa a RC-P6, para LOG-TRC-02 |
| Decisiones de la integradora | Decisiones de la ficha de producción de LOG-TRC-04: TRC04-DD-27 y P-E0-12 (los entregables en `fase-0/`) · P-E2-181 y P-E2-225 (novedades que se contradicen: cuenta la fecha comprometida) · P-E2-619 · P-E2-726 y P-E2-813 (las decisiones del comité simulado, solo como ejercicio; el registro, material del ejercicio) · P-E2-850 (autorización de publicación) · P-E2-854 · P-E2-856 (nombres) · P-E2-857 y P-E2-866 (las dos revisiones) · P-E2-858 · P-E2-859 (sin «_v1-0») · P-E2-860 (clasificación de las copias) · P-E2-861 (el resultado por eslabón, solo con la cita de su registro) · P-E2-862 (la precisión de la fecha que cuenta, a RC-P6) · P-E2-863 · P-E2-871 · P-E2-878 · P-E2-879 (aceptación) · P-E2-882 (aplicación) |
| Archivos que cambian | `repositorio-caso/fase-0/analisis_pedidos_corredor.md` (nuevo) · `repositorio-caso/fase-0/registro_aprobacion_acciones_corredor.md` (nuevo) · `10_biblia_caso_Logística.md` · `00_REGISTRO_CAMBIOS.md` |

| Archivo y sección | Qué cambia |
| --- | --- |
| Biblia, cabecera | La fila «Cambios integrados» suma esta entrada |
| Biblia, «Forma de citar» | Suma «REG-LOGTRC04-…», los registros firmados de laboratorio de LOG-TRC-04 |
| Biblia, 4.2, fila «Análisis de un año de pedidos, tiempos y novedades del corredor» | La columna «Fuente» cita las dos copias de `repositorio-caso/fase-0/` y sus REG, y remite a «Cómo leerlos» |
| Biblia, 4.2 | Párrafo nuevo «Cómo leer el análisis del corredor de la fase 0», después del de la matriz de riesgos: los nueve meses; lo que no es una decisión; los dos títulos de la conclusión 1; las marcas; lo que los registros firmados no sostienen; los roles; el resultado por eslabón; las reglas del curso; los archivos que cita; los pedidos y barrios; el aviso; y la clasificación, con el supuesto de la base mientras G11 siga abierta |
| Biblia, 4.3, fila «Año de pedidos, tiempos por eslabón y novedades del corredor» | La frase que deja el resultado por eslabón al registro firmado suma la cita REG-LOGTRC04-C2.1-01 y REG-LOGTRC04-C2.1-04. La cifra no entra |
| Registro de cambios, sección 5 | Filas nuevas de los dos archivos de `repositorio-caso/fase-0/` |
| Registro de cambios, sección 8, RC-P6 | Suma la precisión de LOG-TRC-04 para los pedidos cuyas novedades se contradicen, sin comprobar si cambia los hechos de la 4.3; sigue «Abierto» |
| Todos los archivos que cambian | Se escriben con fin de línea LF, como están hoy |

Lo que no entra (sección 4 de la entrada): los entregables de C1.1B a C2.2B, los registros y las respuestas del laboratorio; cambios al contenido de las copias (el título de la conclusión 1, las cifras y las diferencias de los registros firmados de C3.1B y C3.2B); la cifra del resultado por eslabón como hecho del caso; la precisión de la fecha que cuenta en la Biblia 4.3; las decisiones del comité simulado como decisiones de TransAndes y funciones nuevas en la Biblia 3.1; la ficha comercial, `01_principios.md`, `04_fichas_cursos.md`, el inventario y las horas de las rutas, que van en la 9.25.

### 9.25 Entrada de LOG-TRC-04 (etapa 6) · Ficha comercial, capacidad, horas de las 26 rutas e inventario

| Campo | Valor |
| --- | --- |
| Estado | Aceptada y aplicada el 2026-12-18 |
| Fecha de aceptación | 2026-12-18 |
| La acepta | Carolina Barraza, integradora del sector |
| Curso que la propone | LOG-TRC-04 |
| Entrada | `LOG-TRC-04/diseno-instruccional/REGISTRO-CAMBIOS_entrada_LOG-TRC-04_E6-fichas_borrador.md` (propuesta el 2026-12-18, al cerrar el curso; versión 4, corregida con las dos revisiones independientes y las decisiones de la integradora, con la corrección de la aceptación en la frase de la sección 5 del inventario) |
| Material que describe | La ficha comercial de LOG-TRC-04 (`LOG-TRC-04/diseno-instruccional/fichas_LOG-TRC-04_propuesta.md`; SHA-256 3ddaa83d6f238499b22a59bbd5570b2b87aa6620fcc116d214a2e0c24769a50f, 50 líneas), con las divergencias 1 y 4 a 12 de la ficha de producción y lo que pasó en cada laboratorio. Las horas de las 26 rutas, recalculadas con las horas que da hoy la sección 4 del inventario a cada curso (`LOG-TRC-04/diseno-instruccional/recalcular_horas_rutas.py` y `horas_rutas_antes_despues.md`) |
| Revisiones independientes | Dos, en AUDITOR · Logística, cada una en una conversación nueva, el 2026-12-18, junto con la 9.24: «aceptar con correcciones» (sin altos y con 5 medios) y una segunda, acotada, «aceptar con correcciones» (sin altos, con 2 medios y 3 bajos). Lo que cambió después (las 26 rutas, el público, la «Aceleración esperada» y los bajos) lo revisó la integradora, sin tercera revisión; la tabla de las 26 rutas la revisó ella y cuadra |
| Cierra | Las filas «Al publicar» de la sección 10.5 de la ficha de producción de LOG-TRC-04 y las divergencias 4 a 8, 11 y 12: todas las divergencias vuelven a la ficha comercial. RC-P4 y RC-P7 (sección 8). La diferencia entre las horas de las rutas y las de LOG-TRC-01 y LOG-TRC-03, sin pendiente abierto; la de LOG-TRC-03, desde la 9.14 |
| Decisiones de la integradora | Decisiones de la ficha de producción de LOG-TRC-04: P-E0-3 y P-E0-9 (Proyecto de Claude, no Claude en Excel) · TRC04-DD-31 y TRC04-DD-36 · P-E1-1 · P-E2-726 · P-E2-785 (divergencias 11 y 12) · P-E2-854 · P-E2-857 y P-E2-866 (las dos revisiones) · P-E2-858 · P-E2-863 (RC-P4 y RC-P7) · P-E2-864 (las celdas «—» y la excepción del inventario) · P-E2-865 (divergencias 4 a 8) · P-E2-870 (las 26 rutas, con las horas de hoy, y la frase de la sección 5 del inventario) · P-E2-871 · P-E2-872 (el público, como la sección 1 de la ficha de producción) · P-E2-873 (la «Aceleración esperada» de `01` no cambia) · P-E2-878 · P-E2-880 (aceptación, con la corrección de la frase) · P-E2-881 (las horas nuevas de las 26 rutas) · P-E2-882 (aplicación) |
| Archivos que cambian | `fichas/LOG-TRC-04.md` · `01_principios.md` · `03_rutas_por_rol.md` · `04_fichas_cursos.md` · `INVENTARIO-Logística.md` · `00_REGISTRO_CAMBIOS.md` |

| Archivo y sección | Qué cambia |
| --- | --- |
| `fichas/LOG-TRC-04.md` | Pasa a ser la propuesta (50 líneas). Antes: SHA-256 c4ad3945159f29e7c1a4b18623a8ebb97cabcf3873d2aae97d9f487622c8d750, que queda como `fichas/LOG-TRC-04-descartado_P-E2-880.md`, sin borrar. Después: SHA-256 3ddaa83d6f238499b22a59bbd5570b2b87aa6620fcc116d214a2e0c24769a50f. Los 25 cambios, en la sección 2 de la entrada |
| `01_principios.md`, fila de LOG-TRC-04, «Capacidades» | «Claude en Excel» pasa a «Proyectos» |
| `04_fichas_cursos.md`, sección de LOG-TRC-04 (líneas 108 a 138) | Las líneas 1 a 31 de la ficha nueva, sin la tabla «Cambios respecto de la versión comercial», como en la 9.19. Ninguna sección se mueve |
| `INVENTARIO-Logística.md`, sección 4, fila de LOG-TRC-04 | La evidencia: «el análisis de un mes de su área y tres acciones propuestas a quien decide, con constancia de envío o la revisión de su jefe.» |
| `INVENTARIO-Logística.md`, sección 4, «Comprobaciones de estructura» | La excepción de LOG-TRC-04 suma las tres celdas de actividad con «—» (clases 1.1, 2.1 y 3.1) y el orden de publicación que lo sostiene |
| `03_rutas_por_rol.md`, «Duración total» de las 26 rutas, e `INVENTARIO-Logística.md`, sección 3, columna «Horas» | La suma de las horas que da hoy la sección 4 del inventario a cada curso: LOG-TRC-01 588 min, LOG-TRC-03 1 187 min, LOG-TRC-04 774 min y LOG-TRC-05 914 min. Las 26 rutas cambian; las que más, +11 h 43 min (4, 5, 6, 12, 14 y 15). La tabla, en la sección 2b de la entrada |
| `INVENTARIO-Logística.md`, sección 5, «Cruces adicionales» | «las horas de cada ruta en `03` son iguales a la suma de las horas de sus fichas» suma «(recalculadas en la entrada 9.25 con las de la sección 4)» |
| Registro de cambios, sección 8 | RC-P4 y RC-P7: «Cerrado por la entrada de LOG-TRC-04 (sección 9.25)» |
| Todos los archivos que cambian | Se escriben con fin de línea LF, como están hoy |

La Biblia y la sección 5 de este registro no cambian.

Lo que no entra (sección 3 de la entrada): la columna «Aceleración esperada» de `01_principios.md`, que no cambia (P-E2-873); la tabla de ubicación del inventario, porque `04_fichas_cursos.md` conserva sus líneas.
