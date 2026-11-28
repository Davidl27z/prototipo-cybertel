# Prototipo · Sistema de Gestión de Cobertura, PQR y Facturación
**TELECOMUNICACIONES CYBERTEL LTDA · Equipo 6 · Ingeniería del Software (PIS701) · Grupo E195 · 2026-II**

Material para las secciones 5 y 6 del Informe Final y para la sustentación.

---

## 5.1 Premisas

| Premisa | Decisión |
|---|---|
| **Fidelidad** | Alta. Es un prototipo web navegable con formularios que validan y datos que cambian: un PQR radicado aparece después en la consulta, y un pago deja la cuenta a paz y salvo. No tiene base de datos real. Todo vive en memoria y se reinicia al recargar la página. |
| **Alcance** | Cubre los seis casos de uso: CU-01 a CU-06. El **caso de uso principal es CU-01 Radicar PQR**, que se recorre completo, con su flujo alterno 3 (queja por cobertura) y sus excepciones 2 (abonado no registrado o inactivo) y 4 (formulario incompleto). **Fuera del alcance:** la gestión interna de la PQR por las áreas (asignar, responder, cerrar y anular, que vienen del diagrama de estados), la facturación electrónica ante la DIAN, la pasarela de pagos real, el envío real de correos y SMS, y el portal de autoservicio del cliente. |
| **Datos** | Ficticios y coherentes entre pantallas. Hay 4 abonados, 3 PQR, 2 facturas de octubre, 3 zonas y 4 nodos de cobertura en el área metropolitana de Bucaramanga. El panel «Datos de prueba» del prototipo los lista. |
| **Dispositivo** | Computador de escritorio en el punto de atención o en la oficina, porque los usuarios son el asesor, el cajero y el administrador. Se adapta a pantallas angostas, pero no se diseñó para celular. |

**Decisión sobre el actor de CU-01:** el prototipo lo hace el **Asesor Comercial** en nombre del abonado, como en el diagrama de secuencia y en la ficha de comportamiento de la semana 13. La Tarea 1 decía «Cliente / Abonado». **Hay que unificar esto en las secciones 2 y 3 del informe.**

**Roles del prototipo (contraseña `demo`):**

| Rol | Módulos |
|---|---|
| Asesor Comercial | P-02 Radicar PQR · P-06 Consultar PQR · P-11 Consultar cobertura |
| Operador de Caja | P-09 Registrar pago · P-06 Consultar PQR |
| Administrador / Facturador | P-07 Facturación · P-12 Actualizar red · P-11 Consultar cobertura |

---

## 5.2 Inventario de pantallas

| Código | Nombre de la pantalla | Se deriva de | Qué hace el usuario ahí |
|---|---|---|---|
| P-00 | Inicio de sesión | No deriva | Elige su rol, ingresa usuario y contraseña. |
| P-01 | Tablero principal | No deriva | Ve indicadores y elige el módulo de su rol. |
| P-02 | Radicar PQR · Identificar abonado | CU-01 (pasos 1–2) | Ingresa documento y código de abonado; el sistema verifica que exista y esté activo. |
| P-03 | Radicar PQR · Datos de la solicitud | CU-01 (pasos 3–4, flujo alterno 3, excepción 4) | Elige tipo, servicio, motivo, escribe la descripción y adjunta evidencia opcional. |
| P-04 | Radicar PQR · Confirmación del radicado | CU-01 (pasos 5–6, «include» Notificar radicado) | Ve el número de radicado, el área asignada, la fecha límite y la notificación enviada. |
| P-05 | Radicar PQR · Abonado no válido | CU-01 (excepción 2) | Ve por qué no se puede radicar y corrige los datos o vuelve al tablero. |
| P-06 | Consultar estado de PQR | CU-02 | Busca por radicado y documento; ve la etapa, el historial y la regla de PQR cerrada. |
| P-07 | Facturación · Seleccionar ciclo | CU-03 (paso 1, precondición) | Elige un ciclo cerrado y lo liquida. |
| P-08 | Facturación · Reporte consolidado | CU-03 (pasos 2–6, «include» Calcular cargos, «extend» Recargo por mora, excepción 2) | Revisa las facturas emitidas, el total y el registro de advertencias. |
| P-09 | Registrar pago de factura | CU-04 | Busca la factura por documento o número, elige el medio de pago y confirma. |
| P-10 | Comprobante de pago | CU-04 | Ve el comprobante y el estado de la cuenta (paz y salvo). |
| P-11 | Consultar cobertura de red | CU-05 | Consulta por dirección o coordenadas y obtiene el dictamen de factibilidad. |
| P-12 | Actualizar infraestructura de red | CU-06 | Cambia los puertos libres y el estado operativo de los nodos. |

---

## 5.3 Mapa de navegación

Para obtener la imagen, pegue el bloque en https://mermaid.live y expórtelo a PNG, o redibújelo en draw.io con las mismas cajas y flechas.

```mermaid
flowchart LR
  P00[P-00 Inicio de sesión] -->|Ingresar| P01[P-01 Tablero]
  P00 -.->|Contraseña errada| P00
  P01 -->|Cerrar sesión| P00

  P01 -->|Radicar PQR| P02[P-02 Identificar abonado]
  P02 -->|Abonado activo| P03[P-03 Datos de la solicitud]
  P02 -.->|No existe / inactivo| P05[P-05 Abonado no válido]
  P02 -->|Cancelar| P01
  P05 -->|Corregir datos| P02
  P05 -->|Volver| P01
  P03 -.->|Campos incompletos| P03
  P03 -->|Radicar PQR| P04[P-04 Confirmación]
  P03 -->|Volver| P02
  P03 -->|Cancelar| P01
  P04 -->|Consultar esta PQR| P06[P-06 Consultar PQR]
  P04 -->|Radicar otra| P02
  P04 -->|Ir al tablero| P01

  P01 -->|Consultar PQR| P06
  P06 -.->|No encontrada| P06
  P06 -->|PQR cerrada: radicar nueva| P02
  P06 -->|Volver| P01

  P01 -->|Facturación| P07[P-07 Seleccionar ciclo]
  P07 -.->|Ciclo abierto / ya liquidado| P07
  P07 -->|Liquidar| P08[P-08 Reporte consolidado]
  P07 -->|Cancelar| P01
  P08 -->|Volver| P07
  P08 -->|Ir al tablero| P01

  P01 -->|Registrar pago| P09[P-09 Registrar pago]
  P09 -.->|Factura ya pagada / efectivo insuficiente| P09
  P09 -->|Confirmar pago| P10[P-10 Comprobante]
  P09 -->|Volver| P01
  P10 -->|Otro pago| P09
  P10 -->|Ir al tablero| P01

  P01 -->|Cobertura| P11[P-11 Consultar cobertura]
  P11 -->|Volver| P01
  P01 -->|Red| P12[P-12 Actualizar red]
  P12 -.->|Valor inválido| P12
  P12 -->|Cancelar| P01
```

Las flechas punteadas son caminos de error. Además, el menú lateral lleva a P-01 desde cualquier pantalla, y «Cerrar sesión» lleva a P-00.

---

## 5.4 Pie sugerido para cada pantalla

Use dos líneas por pantalla: qué hace el usuario ahí y a dónde pasa después.

- **P-00** · El usuario elige su rol y se autentica. Pasa a P-01.
- **P-01** · Ve los indicadores y los módulos de su rol. Pasa al módulo elegido (P-02, P-06, P-07, P-09, P-11 o P-12).
- **P-02** · El asesor identifica al abonado con su documento y su código. Pasa a P-03 si el abonado está activo, o a P-05 si no.
- **P-03** · Registra el tipo, el servicio, el motivo y la descripción de la PQR. Pasa a P-04 al radicar, o se queda en P-03 si faltan campos.
- **P-04** · Entrega el número de radicado y confirma la notificación. Pasa a P-06, a P-02 o a P-01.
- **P-05** · Informa que el abonado no existe o está inactivo y que no se radicó nada. Vuelve a P-02 o a P-01.
- **P-06** · Muestra la etapa y el historial de la PQR. Vuelve a P-01, o pasa a P-02 si la PQR está cerrada.
- **P-07** · El administrador elige un ciclo cerrado. Pasa a P-08, o muestra un error si el ciclo está abierto o ya liquidado.
- **P-08** · Muestra las facturas emitidas, el total y las advertencias. Vuelve a P-07 o a P-01.
- **P-09** · El cajero busca la factura y registra el pago. Pasa a P-10.
- **P-10** · Muestra el comprobante y el estado de la cuenta. Vuelve a P-09 o a P-01.
- **P-11** · El asesor obtiene el dictamen de factibilidad. Vuelve a P-01.
- **P-12** · El administrador actualiza los nodos, y la capacidad de la zona se recalcula. Vuelve a P-01.

---

## 6. Tabla de trazabilidad requisito → pantalla

| Requisito | Enunciado | Pantalla | Observación |
|---|---|---|---|
| RF-01 | El sistema debe registrar solicitudes de PQR asignando un número de radicado único y tipificando el motivo. | P-02, P-03, P-04 · P-05 (error) | Cumplido. Caso de uso principal, con el camino de error dibujado y enlazado. |
| RF-02 | El sistema debe consultar el estado de una PQR mediante el número de radicado y documento del titular. | P-06 | Cumplido. Incluye el aviso «PQR no encontrada». |
| RF-03 | El sistema debe emitir la factura mensual calculando cargos fijos, consumos adicionales y aplicando descuentos o mora. | P-07, P-08 | Cumplido para cargos, consumos, IVA y mora. **Los descuentos no se muestran**: no hay datos de promociones en el modelo y queda pendiente. |
| RF-04 | El sistema debe registrar pagos de facturas actualizando el estado de la cuenta del abonado a paz y salvo. | P-09, P-10 | Cumplido. Incluye los errores «factura ya pagada» y «efectivo insuficiente». |
| RF-05 | El sistema debe consultar la disponibilidad técnica de cobertura ingresando coordenadas o dirección. | P-11 | Cumplido por dirección y por coordenadas. Tres dictámenes posibles: factible, sin capacidad y sin cobertura. |
| RF-06 | El sistema debe actualizar los nodos y zonas de cobertura reflejando la capacidad instalada y disponible. | P-12 | Cumplido. Lo que se cambia aquí se refleja en P-11. |
| RF-07 *(nuevo)* | Una PQR cerrada no puede reabrirse ni cambiar de estado; si el cliente vuelve a reclamar, se radica una PQR nueva. | P-06 | Regla que salió del diagrama de estados (ficha de la semana 13, parte F). **Hay que agregarla al catálogo de la sección 2.** |
| RNF-01 | Respuesta de la consulta de cobertura y estado de PQR en menos de 2,5 s. | — | No se puede demostrar en el prototipo. Se verifica en construcción con pruebas de carga de 100 usuarios. |
| RNF-02 | Cifrado de datos sensibles con TLS 1.3 y AES-256. | — | No se ve en la interfaz. Se verifica en construcción y despliegue. |
| RNF-03 | Disponibilidad mínima del 99,5 %. | — | No se puede demostrar en el prototipo. Se verifica con monitoreo en operación. |

Las pantallas P-00 y P-01 no derivan de ningún requisito funcional: son la entrada y la navegación.

---

## Guion de la demostración (6 minutos)

**Caso principal: CU-01 Radicar PQR.**

1. **P-00** · «Entramos como asesor comercial». Rol Asesor Comercial, contraseña `demo`.
2. **P-01** · «Este es el tablero. Vamos a radicar una queja de una clienta».
3. **P-02 → P-05 (camino de error)** · Documento `91234567`, código `ABN-18833`. «Este abonado está inactivo, así que el sistema no deja radicar ni envía notificaciones». Clic en «Corregir datos».
4. **P-02** · Documento `1098765432`, código `ABN-20451` (Laura Rojas). Clic en «Verificar abonado».
5. **P-03** · Primero se oprime «Radicar PQR» con el formulario vacío para mostrar la excepción 4: los campos quedan en rojo. Luego se llena Tipo **Queja**, servicio **Internet Fibra 300 Mbps** y motivo **Intermitencia del servicio**. Aparecen los datos técnicos precargados (flujo alterno 3). Descripción: *«El internet se cae todas las noches desde hace una semana.»*
6. **P-04** · «El sistema asignó el radicado RAD-2026-000185, lo envió a Soporte Técnico con 15 días hábiles de plazo y notificó a la clienta por correo y SMS».
7. **P-06** · «Consultar esta PQR». Se ve la etapa *Radicada*. Luego se consulta `RAD-2026-000152` para mostrar la regla RF-07 de PQR cerrada.
8. Para cerrar, se mencionan los otros módulos. Si sobra tiempo: P-11 con Floridablanca / Cañaveral da «sin capacidad», y al subir los puertos de ND-FLO-012 en P-12 la misma consulta pasa a «Factible».

## Datos de prueba

| Dato | Valor |
|---|---|
| Abonado activo | CC 1098765432 · ABN-20451 · Laura Camila Rojas Pérez |
| Abonado con factura vencida | CC 1095555210 · ABN-21007 · María Fernanda Suárez León · FAC-2026-10-0412 |
| Abonado sin tarifa (excepción de facturación) | CC 63456789 · ABN-19920 · Sandra Milena Ortiz Rueda |
| Abonado inactivo (camino de error) | CC 91234567 · ABN-18833 · Jorge Enrique Díaz Gómez |
| PQR en trámite / cerrada / vencida | RAD-2026-000184 · RAD-2026-000152 (CC 1098765432) · RAD-2026-000171 (CC 1095555210) |
| Coordenadas con cobertura | 7.1190, -73.1150 |
| Ciclo que se puede liquidar | Ciclo 1 · Noviembre 2026 |

## Cómo publicar el enlace

El prototipo es un solo archivo, `index.html`, y no necesita servidor. Hay tres opciones:
- **Netlify Drop** (https://app.netlify.com/drop): arrastre la carpeta `Prototipo_Cybertel` y obtiene un enlace público.
- **GitHub Pages:** suba `index.html` a un repositorio público y active Pages.
- **Plan B local:** comprima la carpeta y adjunte el .zip. Abriendo `index.html` con doble clic funciona sin internet.

Pruebe el enlace en una ventana de incógnito o en otro computador antes de entregarlo.
