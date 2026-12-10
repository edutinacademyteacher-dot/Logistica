Material de práctica. La empresa, las personas y los datos son ficticios.

# Parte 1 · Política

## 1. Alcance

- Esta política aplica a todas las personas de TransAndes que manejan los documentos DOC-01 a DOC-17 del inventario. También aplica a los conductores de transportadores terceros en lo que toca a las guías (DOC-12) y a sus canales.
- La aprueba el gerente de operaciones. Al aprobarla, aprueba también los canales que la sección 5 marca como aprobados por esta política.
- La única herramienta de IA es el Proyecto de Claude de TransAndes (CAN-08). Ningún documento de un cliente entra a CAN-08 antes de que esta política esté aprobada.
- La IA trabaja solo con los documentos que carga quien opera el proceso. La IA no se conecta al WMS (CAN-02) ni al TMS (CAN-03). La IA no registra nada en ningún sistema. Esto lo decidió el gerente de operaciones.
- El arquitecto de integraciones aprueba cada acceso a datos de clientes.
- En aduanas (PR-01, PR-02 y PR-03), la IA se usa solo después de que el director de aduanas lo apruebe. Esa aprobación se da una sola vez. Lo decidió el gerente de operaciones.
- La documentación de mercancías peligrosas no está en el inventario y no entra a la IA (ver sección 7). Para otros documentos que no están en el inventario: [POR DEFINIR: G11].
- [Propuesta] Las personas se nombran por su rol, nunca por su nombre.
- Esta política propone reglas propias solo donde el gerente de operaciones dijo que las define la política: el canal de las fotos de las guías y el de la traducción de facturas. Lo demás que el material no decide queda como pregunta (ver G23).

## 2. Clasificación de la información

- Cada tipo de documento tiene un nivel y puede tener marcas. Los encuentras en la sección 6, que ya incluye las respuestas del gerente de operaciones.
- Niveles:
  - **Público:** lo puede ver cualquier persona.
  - **Interno:** lo ven solo las personas de TransAndes que lo necesitan para su trabajo.
  - **Confidencial · cliente:** lo ven solo las personas de TransAndes que atienden a ese cliente y lo necesitan.
- Marcas. Se suman al nivel, y se cumplen el nivel y cada marca.
  - **Dato personal:** se usa solo para la finalidad con que se recogió. Nunca va a un canal sin aprobación. Ver sección 4.
  - **Información de seguridad:** la conocen solo quienes operan ese despacho o viaje. Nunca sale por un canal sin aprobación. No entra a CAN-08, según el gerente de operaciones (ver G2).
- Cada documento circula solo por los canales de su fila en la sección 6.
- Documentos con información de más de un cliente:
  - DOC-05: la tabla completa la ve solo el gerente de operaciones.
  - DOC-11: la planilla completa la ve solo el jefe de tráfico.

## 3. Confidencialidad entre clientes

La información de un cliente se usa solo para prestarle el servicio a ese cliente. Nunca se usa ni se muestra en el trabajo de otro cliente. Esta regla se sostiene en estas obligaciones del resumen de contratos:

- Alimentos Cordillera, obligaciones 1 y 2.
- Vitalia, obligación 1.
- Distribuidora Andina, obligaciones 1 y 3.
- Altiplano Sur, obligaciones 1 y 2.

Cómo se cumple:

- En CAN-08, cada cliente tiene su propio espacio. Al espacio de un cliente solo entran las personas que atienden a ese cliente. Esto lo decidió el gerente de operaciones.
- Un documento de un cliente se carga solo en el espacio de ese cliente.
- [Propuesta] Un trabajo con la IA usa los datos de un solo cliente a la vez.
- De DOC-05 entra a la IA solo la parte de un cliente a la vez. Lo decidió el gerente de operaciones.
- DOC-04 tiene una tabla por cliente. Cada tabla se usa solo para ese cliente.
- DOC-13 es de Distribuidora Andina, aunque traiga productos de Alimentos Cordillera. No se le muestra a Cordillera ni se usa en su trabajo sin autorización escrita de Andina (Andina, obligación 3).
- [Propuesta] Los documentos Público e Interno se pueden cargar en cualquier espacio.

## 4. Datos personales

- Llevan la marca Dato personal: DOC-06, DOC-07, DOC-08, DOC-11, DOC-12 y DOC-14.
- Se usan solo para la finalidad con que se recogieron, según la ley de protección de datos aplicable, por confirmar con el área legal.
- Los datos de los tenderos se usan solo para hacer las entregas (Andina, obligación 2).
- Nunca se envían por CAN-06 ni por CAN-07.
- En CAN-08 nunca entran los datos de tenderos, destinatarios y de quien recibe una entrega (nombre, dirección, teléfono y firma). Esto lo decidió el gerente de operaciones. Se aplica la opción que más protege: los documentos con esos datos no entran a CAN-08 (ver G3).
- En CAN-08, el nombre, el documento, la placa o el teléfono de un conductor o de otro trabajador solo aparecen con un código que reemplaza el dato (código seudónimo). Esto aplica a trabajadores propios y de transportadores terceros, y lo decidió el gerente de operaciones.
  - Quién asigna el código: [POR DEFINIR: G5].
  - La licencia de conducción se trata igual que el documento de identidad: [POR DEFINIR: G4].
- En CAN-08 nunca entran credenciales. Lo decidió el gerente de operaciones.
- [Propuesta] La firma digital del declarante nunca entra a la IA.
- Las facturas (DOC-01, DOC-02, DOC-03) y la declaración (DOC-10) no llevan Dato personal. El proveedor, el comprador y el importador son siempre empresas, según el gerente de operaciones.

## 5. Herramientas y canales aprobados

| ID del canal | Herramienta o canal | Para qué se aprueba | Quién lo usa | Rol que lo aprueba |
| --- | --- | --- | --- | --- |
| CAN-01 | Correo corporativo | [Propuesta] Los usos de su fila en la sección 6, solo a los destinatarios que dice esa fila | Todas las áreas | [POR DEFINIR: G10] |
| CAN-02 | WMS | Pedidos, despachos e inventario de los CEDI. [Propuesta] Los usos de su fila en la sección 6. La IA no se conecta a este sistema (lo decidió el gerente de operaciones) | Los CEDI | [POR DEFINIR: G10] |
| CAN-03 | TMS | Viajes y entregas. [Propuesta] Los usos de su fila en la sección 6. La IA no se conecta a este sistema (lo decidió el gerente de operaciones) | Transporte | [POR DEFINIR: G10] |
| CAN-04 | Sistema aduanero | Firmar y transmitir cada declaración con sus documentos soporte. [Propuesta] La IA nunca accede a este sistema | Declarante | [POR DEFINIR: G10] |
| CAN-05 | Sistema de facturación | Facturar los servicios de TransAndes | [POR DEFINIR: G10] | [POR DEFINIR: G10] |
| CAN-08 | Proyecto de Claude de TransAndes | Aprobado por esta política. Usar IA con documentos Público, Interno y Confidencial del cliente, cada uno en el espacio de su cliente (lo decidió el gerente de operaciones). [Propuesta] Traducir las facturas comerciales, en el espacio de cada cliente, después de la aprobación del director de aduanas. Nunca entran la Información de seguridad, las credenciales ni los datos personales de la sección 4 | Quienes operan cada proceso. En el espacio de un cliente, solo quienes atienden a ese cliente | Gerente de operaciones, al aprobar esta política. Arquitecto de integraciones, cada acceso a datos de clientes |
| CAN-09 | Mensajería con cuenta empresarial administrada por TransAndes, con reglas de retención | [Propuesta] Aprobado por esta política como único canal para las fotos de las guías (DOC-12). Quién recibe la foto: [POR DEFINIR: G17]. Cuánto tiempo se guarda: [POR DEFINIR: G18] | Conductores propios y de transportadores terceros. Cómo la envía un conductor de un tercero: [POR DEFINIR: G19]. Un conductor, propio o de un transportador tercero, que no tiene la cuenta de CAN-09 o no puede usarla, no toma la foto de la guía ni la envía por ningún otro canal. Conserva la guía firmada en papel y se la entrega al jefe de tráfico al terminar el viaje. Escala al jefe de tráfico lo que no pueda resolver. | Gerente de operaciones, al aprobar esta política |

Estado de cada canal:

- **Aprobados por esta política:** CAN-08 y CAN-09.
- **En uso, con la aprobación como pregunta para el gerente de operaciones (G10):** CAN-01, CAN-02, CAN-03, CAN-04 y CAN-05.
- **No aprobados:**
  - CAN-06, el traductor público. [Propuesta] Desde que se aprueba la política, las facturas se traducen solo en CAN-08. Antes de la aprobación: [POR DEFINIR: G1].
  - CAN-07, la mensajería personal. [Propuesta] Deja de usarse para las guías desde que se aprueba la política.

## 6. Reglas por tipo de documento

En esta tabla, «CAN-08 (respuesta del gerente)» quiere decir tres cosas: lo aprobó el gerente de operaciones en su respuesta sobre CAN-08; se usa después de aprobar la política; y se usa en el espacio del cliente, con acceso aprobado por el arquitecto de integraciones.

| ID | Tipo de documento | Cliente | Nivel y marcas | Qué se puede hacer | Qué no se puede hacer | Canal | A quién se escala |
| --- | --- | --- | --- | --- | --- | --- | --- |
| DOC-01 | Factura comercial de importación de Vitalia | Vitalia | Confidencial · Vitalia. Sin marcas: el gerente de operaciones confirmó que el proveedor y el comprador son empresas | Usarla en PR-01 y PR-02. Cargarla en CAN-08 después de la aprobación del director de aduanas. [Propuesta] Traducirla en CAN-08. [Propuesta] Pedir a la IA subpartidas candidatas. [Propuesta] Adjuntarla como soporte de DOC-10 | Usarla en el trabajo de otro cliente (Vitalia 1). [Propuesta] Usar una subpartida de la IA que el especialista no dejó en el expediente. [Propuesta] Traducirla en CAN-06 desde que se aprueba la política. Antes: [POR DEFINIR: G1] | CAN-01, solo a quienes atienden a Vitalia [Propuesta] · CAN-04, como soporte de DOC-10 [Propuesta] · CAN-08 (respuesta del gerente) | Auxiliar de aduanas |
| DOC-02 | Factura comercial de exportación de Alimentos Cordillera | Alimentos Cordillera | Confidencial · Alimentos Cordillera. Sin marcas: el gerente de operaciones confirmó que el comprador es una empresa | Usarla en PR-01 y PR-02. Adjuntarla en CAN-04 como soporte (lo confirmó el gerente de operaciones). Cargarla en CAN-08 después de la aprobación del director de aduanas. [Propuesta] Traducirla en CAN-08. [Propuesta] Pedir a la IA subpartidas candidatas | Usarla en el trabajo de otro cliente (Cordillera 1 y 2). Usarla para ofrecer servicios a terceros (Cordillera 2). [Propuesta] Traducirla en CAN-06 desde que se aprueba la política. Antes: [POR DEFINIR: G1] | CAN-01, solo a quienes atienden a Cordillera [Propuesta] · CAN-04 · CAN-08 (respuesta del gerente) | Auxiliar de aduanas |
| DOC-03 | Factura comercial de exportación de Altiplano Sur | Altiplano Sur | Confidencial · Altiplano Sur. Sin marcas: el gerente de operaciones confirmó que el comprador es una empresa | Usarla en PR-01 y PR-02. Adjuntarla en CAN-04 como soporte (lo confirmó el gerente de operaciones). Cargarla en CAN-08 después de la aprobación del director de aduanas. [Propuesta] Traducirla en CAN-08. [Propuesta] Pedir a la IA subpartidas candidatas | Usarla en el trabajo de otro cliente (Altiplano Sur 1 y 2). [Propuesta] Traducirla en CAN-06 desde que se aprueba la política. Antes: [POR DEFINIR: G1] | CAN-01, solo a quienes atienden a Altiplano Sur [Propuesta] · CAN-04 · CAN-08 (respuesta del gerente) | Auxiliar de aduanas |
| DOC-04 | Tabla de tarifas acordadas con cada cliente | Uno por tabla | Confidencial · el cliente de cada tabla (lo decidió el gerente de operaciones). Sin marcas | La ven el gerente comercial y quienes atienden a ese cliente (lo decidió el gerente de operaciones). Cargar en CAN-08 una tabla, en el espacio de su cliente. [Propuesta] Usarla en PR-08 solo para ese cliente | Usar la tabla de un cliente en la oferta de otro. Poner tablas de dos clientes en el mismo espacio | CAN-01, solo al gerente comercial y a quienes atienden a ese cliente [Propuesta] · CAN-05 [Propuesta] · CAN-08 (respuesta del gerente) | Gerente comercial |
| DOC-05 | Volúmenes mensuales por cliente | Los cuatro clientes | Confidencial · Alimentos Cordillera, Vitalia, Distribuidora Andina y Altiplano Sur. Sin marcas | La tabla completa la ve solo el gerente de operaciones (lo decidió él). Cualquier otra persona recibe solo la parte del cliente que atiende (lo decidió el gerente de operaciones). [Propuesta] El gerente de operaciones entrega cada parte. Cargar en CAN-08 la parte de un solo cliente, en su espacio | Entregar la tabla completa a otro rol. Cargar en CAN-08 la tabla completa. Cargar partes de dos clientes juntas | CAN-01, solo dentro del rol responsable [Propuesta] · CAN-08, la parte de un cliente (respuesta del gerente) · Canal para entregar cada parte: [POR DEFINIR: G20] | Gerente de operaciones |
| DOC-06 | Pedidos de Distribuidora Andina para entregar a los tenderos | Distribuidora Andina | Confidencial · Distribuidora Andina. Dato personal. Información de seguridad: la agregó el gerente de operaciones. Razón: la dirección, la ventana de entrega y el pago en efectivo dicen dónde y cuándo hay efectivo | Lo conocen solo quienes operan esa entrega. Usarlo solo para hacer las entregas (Andina 2) | Cargarlo en CAN-08. Lo decidió el gerente de operaciones: lleva Información de seguridad y datos de tenderos. Se aplica la opción que más protege: no entra completo (ver G2 y G3). Enviarlo por CAN-06 o CAN-07. Mostrarlo a otro cliente (Andina 1 y 3) | CAN-02 [Propuesta] · CAN-03 [Propuesta] · CAN-01, solo entre quienes operan esa entrega [Propuesta]. Acceso en CAN-02 y CAN-03: ver G21 | Coordinador de última milla (ver G6) |
| DOC-07 | Base de tenderos de Distribuidora Andina | Distribuidora Andina | Confidencial · Distribuidora Andina. Dato personal | Usarla solo para hacer las entregas (Andina 2) | Cargarla en CAN-08. Lo decidió el gerente de operaciones: trae datos de tenderos. Se aplica la opción que más protege: no entra completa (ver G3). Enviarla por CAN-01, CAN-06 o CAN-07. Usarla para otro fin o para otro cliente | CAN-02 [Propuesta] · CAN-03 [Propuesta]. Acceso: ver G21 | Coordinador de última milla (ver G6) |
| DOC-08 | Programación de los despachos de medicamentos controlados de Vitalia | Vitalia | Confidencial · Vitalia. Información de seguridad. Dato personal: lo agregó el gerente de operaciones, porque la placa queda asociada a su conductor | La conocen solo quienes operan ese despacho (Vitalia 2) | Cargarla en CAN-08. Lo decidió el gerente de operaciones: lleva Información de seguridad. No entra completa (ver G2). Mostrarla a quien no opera ese despacho. Enviarla por un canal sin aprobación | CAN-03 [Propuesta] (ver G21) · CAN-01, solo entre quienes operan ese despacho [Propuesta] | Jefe de tráfico |
| DOC-09 | Registros de temperatura de los envíos de Vitalia | Vitalia | Confidencial · Vitalia. Sin marcas: el gerente de operaciones confirmó que no lleva Información de seguridad | El coordinador HSEQ los entrega a Calidad de Vitalia (lo decidió el gerente de operaciones; Vitalia 3). Cargarlos en CAN-08. [Propuesta] Pedir a la IA el resumen de una excursión. [Propuesta] El coordinador HSEQ revisa el resumen contra los registros antes de entregarlo. [Propuesta] Usarlos en PR-06 para señalar temperaturas fuera de rango | [Propuesta] Pedir a la IA qué hacer con el producto. [Propuesta] Entregar el resumen sin los registros | CAN-01, solo a quienes atienden a Vitalia y a Calidad de Vitalia [Propuesta] · CAN-08 (respuesta del gerente) | Coordinador HSEQ |
| DOC-10 | Declaración de importación para la firma del declarante | El cliente que importa | Confidencial · el cliente que importa. Sin marcas: el gerente de operaciones confirmó que el importador es una empresa | El auxiliar la prepara. Solo el declarante la revisa, la firma y la transmite (lo confirmó el gerente de operaciones). Cargarla en CAN-08 después de la aprobación del director de aduanas. [Propuesta] Pedir a la IA una lista de verificación con las diferencias | [Propuesta] Dar a la IA la firma digital. [Propuesta] Dar a la IA acceso a CAN-04 | CAN-04 [Propuesta] · CAN-01, solo a quienes atienden al cliente que importa [Propuesta] · CAN-08 (respuesta del gerente) | Declarante |
| DOC-11 | Planilla de conductores y vehículos asignados a los viajes | Cada cliente cuyos viajes aparecen. El gerente de operaciones respondió que el viaje identifica al cliente y la carga | Confidencial · cada cliente cuyos viajes aparecen. Tiene más de un cliente. Dato personal. Información de seguridad | La planilla completa la ve solo el jefe de tráfico (lo decidió el gerente de operaciones). [Propuesta] Cada persona recibe solo la parte del viaje que opera | Cargarla en CAN-08. Lo decidió el gerente de operaciones: lleva Información de seguridad. No entra completa (ver G2). Mostrar los viajes de un cliente a otro cliente. Usar el nombre, el documento, la placa o el teléfono de un conductor sin código seudónimo (lo decidió el gerente de operaciones) | CAN-03 [Propuesta] (ver G21) · CAN-01, solo dentro del rol responsable [Propuesta] | Jefe de tráfico |
| DOC-12 | Guía de transporte firmada al entregar | El cliente de la carga | Confidencial · el cliente de la carga. Dato personal. Información de seguridad solo en las guías de medicamentos controlados de Vitalia mientras viajan con el conductor (lo decidió el gerente de operaciones). Se aplica la opción que más protege: la marca sigue hasta que se registra la entrega (ver G8) | Llevar la guía y hacerla firmar. [Propuesta] Registrar la entrega en CAN-03. [Propuesta] Enviar la foto de la guía solo por CAN-09. La guía de controlados la conocen solo quienes operan ese despacho | [Propuesta] Enviar la foto por CAN-07 desde que se aprueba la política. Cargarla en CAN-08. Lo decidió el gerente de operaciones: trae datos de quien recibe. No entra completa (ver G3; las guías de controlados, también G2). Mostrarla a otro cliente | CAN-03 [Propuesta] (ver G21) · CAN-09, único canal para las fotos [Propuesta]. Quién recibe la foto: [POR DEFINIR: G17]. Si CAN-09 no está disponible: ver sección 5, CAN-09 | Conductor, que es su responsable. El conductor escala a [POR DEFINIR: G7] |
| DOC-13 | Reporte semanal de ventas y existencias de los productos de Cordillera que distribuye Andina | Distribuidora Andina | Confidencial · Distribuidora Andina. Sin marcas | Lo ven quienes atienden a Andina. Cargarlo en CAN-08, en el espacio de Andina | Mostrarlo a Alimentos Cordillera sin autorización escrita de Andina (Andina 3). Cargarlo en el espacio de Cordillera. Usarlo en el trabajo de Cordillera | CAN-02 [Propuesta] (ver G21) · CAN-01, solo dentro del rol responsable [Propuesta] · CAN-08 (respuesta del gerente) | Gerente de CEDI |
| DOC-14 | Seguimiento de los viajes de concentrado de Altiplano Sur al puerto | Altiplano Sur | Confidencial · Altiplano Sur. Información de seguridad. Dato personal: lo agregó el gerente de operaciones, por la placa | Lo conocen solo quienes operan ese viaje | Cargarlo en CAN-08. Lo decidió el gerente de operaciones: lleva Información de seguridad. No entra completo (ver G2). Mostrarlo a otro cliente (Altiplano Sur 1 y 2). Enviarlo por un canal sin aprobación | CAN-03 [Propuesta] (ver G21) · CAN-01, solo entre quienes operan ese viaje [Propuesta] | Planeador de transporte |
| DOC-15 | Procedimientos de operación de los CEDI | Ninguno | Interno. Sin marcas: el gerente de operaciones confirmó que nombran roles, no personas | Lo ven las personas de TransAndes que lo necesitan. Cargarlo en CAN-08 | Enviarlo fuera de TransAndes | CAN-01 [Propuesta] · CAN-02 [Propuesta] · CAN-08 (respuesta del gerente) | Gerente de CEDI |
| DOC-16 | Portafolio de servicios publicado en el sitio web | Ninguno | Público. Sin marcas: el gerente de operaciones confirmó que no trae nombres de personas | Usarlo y compartirlo libremente. Cargarlo en CAN-08 | [Propuesta] Agregarle información de un cliente | CAN-01 [Propuesta] · CAN-08 (respuesta del gerente) | Gerente comercial |
| DOC-17 | Nomenclatura arancelaria vigente | Ninguno | Público. Sin marcas | Usarla libremente. [Propuesta] Cargarla en cualquier espacio de CAN-08 para PR-01 | Tomar una subpartida de la IA como clasificación definitiva | CAN-01 [Propuesta] · CAN-04 [Propuesta] · CAN-08 (respuesta del gerente) | Especialista en clasificación arancelaria |

## 7. Decisiones reservadas

La IA prepara o propone. La decisión es siempre del responsable.

| Decisión | Responsable | Lo que la IA puede preparar o proponer antes |
| --- | --- | --- |
| Aprobar que PR-01, PR-02 y PR-03 usen IA. Se aprueba una sola vez. La agregó el gerente de operaciones | Director de aduanas | Nada. La IA no se usa en aduanas antes de esta aprobación |
| Clasificación definitiva de la mercancía | Especialista en clasificación arancelaria | [Propuesta] Subpartidas candidatas de DOC-17, cada una con su razón. Las descripciones ambiguas, señaladas. La traducción de la descripción. El especialista envía solo el campo descripción. Solo la clasificación que el especialista deja en el expediente pasa a PR-02 |
| Dejar el expediente listo para el declarante | Auxiliar de aduanas | [Propuesta] Diferencias entre la factura y la declaración. Documentos soporte que faltan. Borrador de la declaración. Nada de esto limita la revisión completa del auxiliar |
| Revisar, firmar con firma digital y transmitir la declaración | Declarante | [Propuesta] Lista de verificación del expediente con sus diferencias. Nunca la firma ni la transmisión |
| Revisar la carga, su segregación y la documentación, y autorizar o no el despacho de mercancías peligrosas | Coordinador HSEQ | Solo formatos en blanco de la lista de revisión que defina el coordinador HSEQ (lo confirmó el gerente de operaciones) |
| Asignar cada viaje a un conductor y un vehículo | Jefe de tráfico | Nada. DOC-08, DOC-11 y DOC-14 llevan Información de seguridad y no entran a CAN-08 (lo decidió el gerente de operaciones; ver G2) |
| Decidir qué se hace cuando falla una verificación del vehículo | Jefe de tráfico | [POR DEFINIR: G11]. Los resultados de la verificación no están en el inventario. [Propuesta] El jefe de tráfico recibe siempre los resultados completos |
| Decidir la acción ante cada excepción en ruta | Analista de monitoreo | [Propuesta] Con DOC-09: temperaturas fuera de rango, priorizadas, con acciones posibles. [Propuesta] El analista ve todas las alertas. Con DOC-14: nada, porque no entra a CAN-08 (ver G2). El analista responde también por lo que la IA le señale (lo decidió el gerente de operaciones). Hoy no hay un sistema que detecte excepciones solo (lo dijo el gerente de operaciones) |
| Decidir qué se comunica al cliente ante una excepción | Analista de monitoreo | [Propuesta] Borrador del mensaje. La IA no lo envía |
| Entregar los registros de temperatura a Calidad de Vitalia | Coordinador HSEQ (lo decidió el gerente de operaciones) | [Propuesta] Resumen de la excursión con temperatura máxima, temperatura mínima y lecturas fuera de rango con su hora. El coordinador HSEQ lo revisa contra los registros. El resumen acompaña los registros y no los reemplaza |
| Decidir qué se hace con el producto ante una excursión de temperatura | Calidad de Vitalia | Nada. [Propuesta] La IA no recomienda un destino del producto |
| Decidir la tarifa de cada servicio y las ofertas a cada cliente | Gerente comercial | [Propuesta] Análisis de los volúmenes de un solo cliente y borrador de oferta para ese mismo cliente. Usa su tabla de DOC-04 y su parte de DOC-05 |

**Regla de PR-04 (mercancías peligrosas).** La documentación de mercancías peligrosas no está en el inventario. Por eso no entra a la IA mientras no esté en el inventario y clasificada en la matriz. PR-04 se queda sin IA, salvo los formatos en blanco de la lista de revisión. La autorización de cada despacho es siempre del coordinador HSEQ. Esto lo decidió el gerente de operaciones.

## 8. Incidentes y sanciones

- **Incidente:** cualquier acceso no autorizado a la información de un cliente o de sus tenderos.
- **Qué casos cuentan y quién debe reportarlos:** [POR DEFINIR: G22].
- **Quién recibe el reporte:** [POR DEFINIR: G12].
- **Aviso al cliente.** TransAndes avisa a cada cliente según su contrato:
  - Alimentos Cordillera, obligación 4.
  - Vitalia, obligación 4.
  - Distribuidora Andina, obligación 4, que incluye la información de sus tenderos.
  - Altiplano Sur, obligación 3.
- **Quién avisa y en qué plazo:** [POR DEFINIR: G13].
- **Sanción por incumplir la política:** [POR DEFINIR: G14].
- **Usos anteriores de CAN-06 y CAN-07:** si son incidentes que hay que avisar queda [POR DEFINIR: G15].

# Parte 2 · Prácticas actuales

| Práctica | Canal de hoy | Decisión | Canal aprobado | Por qué |
| --- | --- | --- | --- | --- |
| Los analistas traducen facturas comerciales (DOC-01, DOC-02, DOC-03) | CAN-06, traductor público en línea, sin contrato y sin aprobación | [Propuesta] Se reemplaza por CAN-08 desde que se aprueba la política. Antes de la aprobación: [POR DEFINIR: G1] | [Propuesta] CAN-08, en el espacio de cada cliente, después de la aprobación del director de aduanas | El gerente de operaciones dijo que este canal lo define la política. Las facturas son Confidencial de su cliente. CAN-06 es un servicio externo sin contrato. La regla provisional del gerente no se aplica: ver G1 |
| Los conductores, propios y terceros, envían fotos de las guías (DOC-12) | CAN-07, mensajería personal, sin aprobación | [Propuesta] CAN-07 deja de usarse para las guías desde que se aprueba la política | [Propuesta] CAN-09, único canal para las fotos de las guías. Si CAN-09 no está disponible: ver sección 5, CAN-09 | El gerente de operaciones dijo que este canal lo define la política. DOC-12 lleva Dato personal, que nunca va a un canal sin aprobación (plantilla). Las guías de Andina traen datos de tenderos (Andina 2). Las guías de controlados de Vitalia llevan Información de seguridad. CAN-09 tiene cuenta administrada por TransAndes y reglas de retención |

# Parte 3 · Versión para la agencia de aduanas

## Alcance

- Esta versión es para ti si trabajas en la agencia de aduanas como especialista en clasificación arancelaria, auxiliar de aduanas, declarante o director de aduanas.
- Cubre las facturas comerciales (DOC-01, DOC-02, DOC-03), la declaración de importación (DOC-10) y la nomenclatura (DOC-17).
- La única herramienta de IA es el Proyecto de Claude de TransAndes (CAN-08).
- No uses la IA hasta que el director de aduanas apruebe su uso en PR-01, PR-02 y PR-03.
- El arquitecto de integraciones aprueba cada acceso a datos de clientes.
- [Propuesta] Traduce las facturas solo en CAN-08, en el espacio del cliente, después de esa aprobación.
- [Propuesta] No traduzcas facturas en CAN-06 desde que se aprueba la política. Antes de la aprobación: [POR DEFINIR: G1].
- Solo el declarante firma y transmite cada declaración.
- [Propuesta] No le des a la IA la firma digital ni acceso al sistema aduanero (CAN-04).

## Confidencialidad entre clientes

- Usa la información de un cliente solo para el trámite de ese cliente.
- Carga cada factura y cada declaración solo en el espacio de su cliente en CAN-08.
- [Propuesta] Trabaja con la IA un cliente a la vez.
- [Propuesta] Envía cada documento por correo (CAN-01) solo a quienes atienden a ese cliente.
- Esto se sostiene en Cordillera 1 y 2, Vitalia 1 y Altiplano Sur 1 y 2.

## Datos personales

- Las facturas y la declaración no llevan Dato personal. El proveedor, el comprador y el importador son empresas, según el gerente de operaciones.
- Nunca cargues credenciales en CAN-08.
- [Propuesta] Nunca cargues la firma digital en la IA.

## Reglas por tipo de documento

| ID | Tipo de documento | Cliente | Nivel y marcas | Qué se puede hacer | Qué no se puede hacer | Canal | A quién se escala |
| --- | --- | --- | --- | --- | --- | --- | --- |
| DOC-01 | Factura de importación de Vitalia | Vitalia | Confidencial · Vitalia. Sin marcas | Usarla en PR-01 y PR-02. Cargarla en CAN-08 después de la aprobación del director de aduanas. [Propuesta] Traducirla en CAN-08. [Propuesta] Pedir subpartidas candidatas. [Propuesta] Adjuntarla como soporte de DOC-10 | Usarla para otro cliente. [Propuesta] Usar una subpartida de la IA que el especialista no dejó en el expediente. [Propuesta] Traducirla en CAN-06 desde que se aprueba la política. Antes: [POR DEFINIR: G1] | CAN-01, solo a quienes atienden a Vitalia [Propuesta] · CAN-04, como soporte [Propuesta] · CAN-08 | Auxiliar de aduanas |
| DOC-02 | Factura de exportación de Alimentos Cordillera | Alimentos Cordillera | Confidencial · Alimentos Cordillera. Sin marcas | Usarla en PR-01 y PR-02. Adjuntarla en CAN-04 como soporte. Cargarla en CAN-08 después de la aprobación del director de aduanas. [Propuesta] Traducirla en CAN-08. [Propuesta] Pedir subpartidas candidatas | Usarla para otro cliente. Usarla para ofrecer servicios a terceros. [Propuesta] Traducirla en CAN-06 desde que se aprueba la política. Antes: [POR DEFINIR: G1] | CAN-01, solo a quienes atienden a Cordillera [Propuesta] · CAN-04 · CAN-08 | Auxiliar de aduanas |
| DOC-03 | Factura de exportación de Altiplano Sur | Altiplano Sur | Confidencial · Altiplano Sur. Sin marcas | Usarla en PR-01 y PR-02. Adjuntarla en CAN-04 como soporte. Cargarla en CAN-08 después de la aprobación del director de aduanas. [Propuesta] Traducirla en CAN-08. [Propuesta] Pedir subpartidas candidatas | Usarla para otro cliente. [Propuesta] Traducirla en CAN-06 desde que se aprueba la política. Antes: [POR DEFINIR: G1] | CAN-01, solo a quienes atienden a Altiplano Sur [Propuesta] · CAN-04 · CAN-08 | Auxiliar de aduanas |
| DOC-10 | Declaración de importación | El cliente que importa | Confidencial · el cliente que importa. Sin marcas | El auxiliar la prepara. Solo el declarante la revisa, la firma y la transmite. Cargarla en CAN-08 después de la aprobación del director de aduanas. [Propuesta] Pedir una lista de verificación con las diferencias | [Propuesta] Dar a la IA la firma digital. [Propuesta] Dar a la IA acceso a CAN-04 | CAN-04 [Propuesta] · CAN-01, solo a quienes atienden al cliente que importa [Propuesta] · CAN-08 | Declarante |
| DOC-17 | Nomenclatura arancelaria vigente | Ninguno | Público. Sin marcas | Usarla libremente. [Propuesta] Cargarla en cualquier espacio de CAN-08 | Tomar una subpartida de la IA como clasificación definitiva | CAN-01 [Propuesta] · CAN-04 [Propuesta] · CAN-08 | Especialista en clasificación arancelaria |

## Decisiones reservadas

| Decisión | Responsable | Lo que la IA puede preparar o proponer antes |
| --- | --- | --- |
| Aprobar que PR-01, PR-02 y PR-03 usen IA, una sola vez | Director de aduanas | Nada |
| Clasificación definitiva de la mercancía | Especialista en clasificación arancelaria | [Propuesta] Subpartidas candidatas con su razón. Descripciones ambiguas. Traducción de la descripción. El especialista envía solo el campo descripción. Solo pasa a PR-02 la clasificación que deja el especialista |
| Dejar el expediente listo para el declarante | Auxiliar de aduanas | [Propuesta] Diferencias entre la factura y la declaración. Documentos soporte que faltan. Borrador de la declaración. El auxiliar revisa siempre el expediente completo |
| Revisar, firmar y transmitir la declaración | Declarante | [Propuesta] Lista de verificación con las diferencias. Nunca la firma ni la transmisión |

## Incidentes y sanciones

- Un incidente es cualquier acceso no autorizado a la información de un cliente.
- Qué casos cuentan y quién debe reportarlos: [POR DEFINIR: G22].
- Quién recibe el reporte: [POR DEFINIR: G12].
- TransAndes avisa al cliente según su contrato: Cordillera 4, Vitalia 4 y Altiplano Sur 3.
- Quién avisa y en qué plazo: [POR DEFINIR: G13].
- Sanción: [POR DEFINIR: G14].
- Las facturas ya traducidas en CAN-06: [POR DEFINIR: G15].

# Parte 4 · Preguntas para el gerente de operaciones

| N.º | Pregunta | Opciones | Regla que cambia |
| --- | --- | --- | --- |
| G1 | **Choque con los contratos.** Usted permitió seguir traduciendo en CAN-06 las facturas sin precios mientras se aprueba la política. Eso choca con el resumen de contratos por dos razones. Primero, una factura sin precios conserva compradores, destinos, toneladas, cantidades y descripción del producto. Altiplano Sur 1 los declara confidenciales, y Cordillera 1 y Vitalia 1 limitan su uso al servicio. CAN-06 es un proveedor sin contrato. Segundo, según el inventario, todas las facturas traen precios. Tampoco se sabe si CAN-06 es una herramienta de IA; si lo es, el inventario prohíbe cargar documentos de clientes antes de aprobar la política. ¿Qué se hace en la transición? | a) No se usa CAN-06. Hasta aprobar la política, una persona de TransAndes traduce sin IA. b) Se usa CAN-06 solo si el área legal confirma que los contratos lo permiten. c) Otra que decida usted con el área legal | DOC-01, DOC-02, DOC-03 (Parte 1 y Parte 3); Parte 2, fila 1 |
| G2 | Usted dijo que la información de seguridad nunca entra a CAN-08. Apliqué la lectura que más protege: los documentos con esa marca no entran completos. ¿Es esa la lectura? | a) Sí, no entran completos. b) Entran sin los campos que producen la marca | DOC-06, DOC-08, DOC-11, DOC-12 (controlados), DOC-14; decisiones de PR-05 y PR-06 |
| G3 | Usted dijo que los datos personales de tenderos, destinatarios y de quien recibe nunca entran a CAN-08. Apliqué la lectura que más protege: los documentos que los traen no entran completos. ¿Es esa la lectura? | a) Sí, no entran completos. b) Entran sin nombre, dirección, teléfono ni firma | DOC-06, DOC-07, DOC-12 |
| G4 | La licencia de conducción no está en su lista de datos de trabajadores que solo aparecen con código seudónimo. ¿Se trata igual? | a) Sí, solo con código seudónimo. b) No entra nunca. c) Puede entrar | Sección 4; DOC-11 |
| G5 | ¿Quién asigna el código seudónimo y guarda la tabla que lo une con la persona? | a) Jefe de tráfico. b) Arquitecto de integraciones. c) Otro rol | Sección 4; DOC-08, DOC-11, DOC-14 |
| G6 | La matriz asigna DOC-06 y DOC-07 al coordinador de última milla, que no está en roles_transandes.md. ¿Qué rol es? | a) Se agrega a los roles. b) Lo asume otro rol: jefe de tráfico, gerente de CEDI u otro | DOC-06, DOC-07: A quién se escala |
| G7 | El responsable de DOC-12 es el conductor. ¿A quién escala el conductor? | a) Jefe de tráfico. b) Coordinador de última milla (según G6). c) Analista de monitoreo | DOC-12 |
| G8 | ¿La guía de medicamentos controlados de Vitalia deja de llevar Información de seguridad al entregarse? Apliqué que la conserva hasta que se registra la entrega | a) Termina al firmarse la entrega. b) La conserva siempre | DOC-12; foto por CAN-09 |
| G9 | Eliminada: la política aprueba CAN-09 como único canal para las fotos de las guías | — | — |
| G10 | ¿Qué rol aprueba CAN-01, CAN-02, CAN-03, CAN-04 y CAN-05, y quién usa CAN-05? | a) Gerente de operaciones. b) Arquitecto de integraciones. c) Un rol por canal | Sección 5 |
| G11 | Fuera de mercancías peligrosas, ¿qué pasa con los documentos que no están en el inventario, como los resultados de la verificación del vehículo? | a) La misma regla de PR-04: no entran a la IA hasta estar clasificados. b) Se agregan al inventario y a la matriz ahora | Sección 1; decisión «falla de verificación del vehículo» |
| G12 | ¿Quién recibe el reporte de un incidente? | a) Gerente de operaciones. b) Arquitecto de integraciones. c) Director de aduanas, para la agencia. d) Otro rol | Sección 8; Parte 3 |
| G13 | ¿Quién avisa al cliente y en qué plazo? Los contratos no dan plazo | a) Gerente comercial. b) Gerente de operaciones. c) Otro rol, con el plazo que confirme el área legal | Sección 8; Parte 3 |
| G14 | ¿Qué sanción aplica por incumplir la política, para personas propias y para conductores de terceros? | a) La que defina el reglamento interno de TransAndes. b) Para terceros, la que diga su contrato con TransAndes. c) Otra | Sección 8; Parte 3 |
| G15 | Las facturas ya traducidas en CAN-06 y las guías ya enviadas por CAN-07, ¿son acceso no autorizado que hay que avisar a los clientes (Cordillera 4, Vitalia 4, Andina 4, Altiplano Sur 3)? | a) Sí, se avisa. b) No. c) Lo decide el área legal | Sección 8; Partes 2 y 3 |
| G16 | ¿El área legal confirma que los contratos permiten tratar información Confidencial del cliente en CAN-08? El material no dice si TransAndes tiene contrato con el proveedor de CAN-08: solo dice «plan Team» | a) Sí. b) No: en CAN-08 entran solo Público e Interno | Todas las filas con CAN-08 |
| G17 | ¿Quién recibe en CAN-09 la foto de la guía? En las guías de controlados, solo quienes operan ese despacho | a) Jefe de tráfico. b) Coordinador de última milla (según G6). c) Analista de monitoreo. d) Otro rol | Sección 5, CAN-09; DOC-12 |
| G18 | ¿Cuánto tiempo se guarda la foto en CAN-09 y en el teléfono del conductor? | a) Hasta que se registra la entrega en CAN-03. b) El plazo que confirme el área legal. c) Otro plazo | Sección 5, CAN-09; DOC-12 |
| G19 | ¿Cómo envía la foto un conductor de un transportador tercero? | a) Con una cuenta empresarial de CAN-09 administrada por TransAndes, en su propio teléfono. b) Con un teléfono que entrega TransAndes. c) Otra forma | Sección 5, CAN-09; DOC-12; Parte 2, fila 2 |
| G20 | ¿Por qué canal recibe cada persona la parte de DOC-05 del cliente que atiende? | a) CAN-01, solo a quien atiende ese cliente. b) CAN-08, en el espacio de ese cliente. c) Otro | DOC-05 |
| G21 | ¿El WMS (CAN-02) y el TMS (CAN-03) limitan el acceso por cliente y por despacho? | a) Sí. b) No: hay que limitarlo antes de que circulen allí documentos con Información de seguridad o de más de un cliente | DOC-06, DOC-07, DOC-08, DOC-11, DOC-12, DOC-13, DOC-14 |
| G22 | ¿Qué casos cuentan como incidente y quién debe reportarlos? | a) Cargar un documento en el espacio de otro cliente, enviarlo por un canal que no está en su fila, o cargar en CAN-08 Información de seguridad, credenciales o datos personales prohibidos; los reporta quien los vea. b) Otra lista y otro responsable | Sección 8; Parte 3 |
| G23 | El archivo de respuestas dice: «Lo que estas respuestas no deciden lo decide la política». ¿Permite que la política proponga reglas en todo lo que sus respuestas no deciden? | a) No: la política propone solo donde usted dijo que la define (fotos de las guías y traducción de facturas); lo demás queda como pregunta. Es la lectura aplicada. b) Sí: las preguntas G se pueden convertir en reglas [Propuesta] | Todas las preguntas G |
