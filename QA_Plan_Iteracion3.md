# Plan de Pruebas — Iteración 3 GELOX

Tarea del Project: **209** — Plan de pruebas por módulo · Jue 26/11/2026  
Responsable: Israel Bulla Rey (QA)  
Formato: los casos de aceptación siguen el formato del documento de casos (Contexto / Datos de entrada / Criterios de aceptación / Resultado esperado / Resultado obtenido); los casos complementarios, el de `QA_Plan_Iteracion1.md` (ID / Caso / Tipo / Precondición / Pasos / Resultado esperado).  
Fuentes: Planificación de Alcance Global (HU-18 y HU-19, cierre), FP-15: §1.2–§1.4, §1.6, §2.14–§2.19 (HU-18, HU-19, RF63–RF71) y §4.1–§4.3, y Plan de trabajo — Iteración 3 GELOX (E3). Punto de partida: `QA_Plan_Iteracion1.md`, `QA_Plan_Voz_Iteracion1.md` y `QA_Plan_IT2.md`.

Numeración: los casos de aceptación son **CP-44 … CP-54** (tarea 210, `Casos_de_Prueba_Funcionales_RF63_RF71_reducido.docx`, planeados por Israel Bulla Rey el 25/11/2026), que siguen la numeración del FP-15 (la Iteración 2 termina en CP-43) y están en FP-15 §4.3. Los IDs CP-63-nn … CP-71-nn, CP-TEN, INT y CP-REG son casos complementarios por API y negativos para las tareas 211–214. La matriz de trazabilidad relaciona ambos.

> Este plan sigue el FP-15, el Plan de trabajo E3 alineado al FP-15 y el documento de casos de la tarea 210, contrastados con el código de `main` al 27/11/2026. Los once casos de aceptación se ejecutaron el 27/11 y salieron **Aprobados** (ver «Resultados de los casos de aceptación»).

## Alcance
RF63, RF64 (HU-19, cierre) — Catálogo y proveedores multimarca  
RF65, RF66 (HU-19, cierre) — Políticas de crédito y liquidación  
RF67, RF68 (HU-19, cierre) — Exportación de pedidos y reportes  
RF69, RF70, RF71 (HU-18, cierre) — Panel y gobierno de la plataforma  
Transversal — Aislamiento entre distribuidoras, cuotas del plan, auditoría y cruces entre módulos (recomendación, voz, ventas, planillas)

Fuera de alcance: cambios funcionales a RF46–RF62 (solo entran como regresión).

---

## 1. Tipos de prueba

| Tipo | Qué se comprueba | Herramienta | Tarea |
|------|------------------|-------------|-------|
| Funcional | Cada criterio de aceptación de HU-18 y HU-19 por API y por pantalla | Postman `GELOX_IT3.postman_collection.json` + Chrome | 211 |
| Integración | Cruces entre módulos: catálogo ↔ inventario, proveedor ↔ recomendación, esquema ↔ liquidación, plantilla ↔ pedido (manual, recomendación y voz) | Chrome + Postman sobre Render | 212 |
| Aislamiento | La distribuidora B no ve ni edita proveedores, categorías, políticas, esquemas, plantillas, reportes ni auditoría de A | Postman con el token de cada distribuidora | 213 |
| Cuotas | Al alcanzar el límite de usuarios, productos, comerciantes o almacenamiento la operación responde 409 CUOTA_PLAN_ALCANZADA y no guarda nada; al pasar el límite de llamadas IA la voz sigue con el clasificador de respaldo (FP-15 §2.16.2) | Postman + pantalla, plan con cuotas pequeñas | 213 |
| Auditoría | Cada operación crítica deja su fila con fecha_hora, IP, distribuidora y usuario | `GET /api/plataforma/auditoria` + tabla `auditoria` | 213 |
| Regresión | RF46–RF62 siguen funcionando después de V9 y V10 y de los cambios a categorías, liquidación y exportación | `./mvnw test`, Postman `GELOX_IT2` y `GELOX_RF55_RF57`, flujos en navegador | 214, 222 |
| Aceptación con el cliente | El cliente ejecuta los casos sobre el despliegue | Sesión sobre `https://gelox-frontend.onrender.com` | 215, 223 |
| Unitaria backend | Reglas de cada RF (JUnit 5 + Mockito en `rf63` … `rf71`) | `./mvnw test` | Cada desarrollador antes del PR; 201 |

---

## 2. Ambiente

| Elemento | Valor |
|----------|-------|
| Ambiente de pruebas | Render: backend `https://gelox-backend.onrender.com`, frontend `https://gelox-frontend.onrender.com` |
| Versión | Rama `main` después del merge `develop → main` de la tarea 201 (Vie 27/11) |
| Base de datos | Supabase con V9 (`V9__auditoria_y_cuotas_plan.sql`) y V10 (`V10__catalogo_credito_exportacion.sql`) aplicadas; respaldo tomado antes del merge |
| Frontend | Rama `develop` de `gelox-frontend` desplegada en Render sin ninguna variable `VITE_USAR_MOCK_*` en `true` (`IT2`, `IT3`, `CREDITO`, `EXPORTACION`, `USUARIOS`, `VOZ`); los datos simulados solo se activan con la variable en `true` y sin ella se usa el backend |
| Local | JDK 25, `sh ./mvnw test` desde Git Bash; frontend con `pnpm build` (o `npx vite build`) |
| Exportaciones | Excel (Apache POI) y PDF (librería agregada en la tarea 190) abiertos en Excel/LibreOffice y en un lector de PDF |

---

## 3. Datos de prueba

### 3.1 Distribuidoras y cuentas
| Dato | Detalle | Para |
|------|---------|------|
| Distribuidora A: Mágico Sabor | Tenant piloto. Tras V10 tiene el proveedor «Nutresa» (1 día hábil, monto mínimo $0) en todos sus productos; categorías PALETAS, CONOS, FAMILIARES y VASOS en tabla; política de crédito por defecto con cupo $50.000, plazo 0 y SOLO_ALERTA; esquema MARGEN. Tras V9 tiene el plan migrado de su texto (PILOTO), sin límites. | Regresión y migración |
| Distribuidora B: de prueba | Ya existía cuando se ejecutaron los casos del 27/11: en CP-52 el plan de cuotas pequeñas se asignó a «Distribuidora Sur». No sirve Helados Prueba (`helados-prueba`): quedó «Inactivo / Archivado» en CP-39 y ese estado es final | Aislamiento, cuotas, aceptación |
| Cuentas | SUPERADMINISTRADOR; Gerente (ADMINISTRADOR) de A y de B; Encargado de Inventarios y Encargado de Ventas de B | Roles y 403 |

Las credenciales no se escriben en este archivo; se comparten por el canal del equipo.

### 3.2 Datos de la distribuidora B
| Dato | Valor propuesto |
|------|-----------------|
| Proveedor 1 | «Distribuciones Andina S.A.S», NIT 900123456, contacto «Carlos Rojas», teléfono 3000000001, correo de prueba; tiempo de entrega 2 días hábiles y monto mínimo $ 100.000 (CP-44 los cambia a 3 días hábiles y $ 150.000) |
| Proveedor 2 | «Lácteos del Norte Ltda», NIT 900654321, contacto «Rosa Pérez»; tiempo de entrega 1 día (no hábil), monto mínimo $ 50.000 |
| Categorías propias | «Bebidas» (orden 1) y «Snacks» (orden 2) |
| Unidad y factor | Unidad PAQ «Paquete»; factor 1 PAQ = 6 UN |
| Productos | Gaseosa Cola 400 ml (SKU GC-400, Marca Sur, Andina, Bebidas, 12 por caja, costo $ 1.200, comerciante $ 1.600, público $ 2.000, stock mínimo 24); Galleta Vainilla (GV-100, Dulce Sur, Lácteos del Norte, Snacks, 1 PAQ = 6 UN, $ 800 / $ 1.100 / $ 1.500); Agua Mineral 600 ml (AM-600, Marca Sur, Andina, Bebidas, 12 por caja, $ 700 / $ 1.000 / $ 1.300) |
| Comerciantes de B | 2 activos (para llegar al límite de Plan Mini en CP-53) |
| Comerciante de crédito (Mágico Sabor) | «Juan»: planilla anterior con saldo $ 30.000 vencida y la planilla del ejemplo 3.3. En CP-49 recibe la excepción cupo $ 50.000, plazo 0, BLOQUEAR y luego pasa a cupo $ 20.000, plazo 0, SOLO_ALERTA. |
| Plantilla de exportación | Distribuciones Andina, modo GENERAR_FILAS: 1 CODIGO_PROVEEDOR «Código», 2 NOMBRE_PRODUCTO «Producto», 3 CANTIDAD_CAJAS «Cajas», 4 PRECIO_UNITARIO «Precio», 5 SUBTOTAL «Total», 6 TEXTO_FIJO «Cliente» = CLI-0457. Homologación: Gaseosa Cola 400 ml = AND-7781 (Agua Mineral sin código) |
| Plan con cuotas pequeñas | «Plan Mini», descripción «Plan de pruebas con cuotas pequeñas», precio mensual $ 50.000 (CP-52 lo edita a $ 60.000); máx. 3 usuarios (incluye al gerente titular), 3 productos, 2 comerciantes, almacenamiento 5 MB y 2 consultas de voz al LLM por mes. Asignado a B con motivo «Pruebas de cuotas» |
| Identidad | Logo, nombre comercial y color primario distintos a los de Mágico Sabor (para revisar los encabezados de Excel y PDF) |

### 3.3 Ejemplo para validar la liquidación (RF66)
Ejemplo de FP-15 §2.17.4.

Precios de Mágico Sabor: Aloha Paleta Niveles (1076473) precio al público $ 3.000 y al comerciante $ 2.400; Jet Paleta Vainilla (1051367) $ 5.000 y $ 4.600. Planilla del comerciante «Juan»: Niveles 24 despachadas y 4 devueltas (**20 vendidas**); Jet 14 despachadas y 2 devueltas (**12 vendidas**).

| | MARGEN | COMISION 18 % | TARIFA_FIJA $ 15.000 |
|---|---|---|---|
| Total vendido al público | $ 120.000 | $ 120.000 | $ 120.000 |
| Ganancia del comerciante (`ganancia_comerciante`) | $ 16.800 | $ 21.600 | $ 15.000 |
| Monto que se cobra (`total_ganancia`) | **$ 103.200** | **$ 98.400** | **$ 105.000** |

Crédito con MARGEN y la política de Mágico Sabor (cupo $ 50.000, plazo 0, SOLO_ALERTA): Juan debía $ 30.000; al liquidar entrega $ 80.000 de $ 103.200 → saldo de la planilla **$ 23.200**. Al día siguiente la deuda es **$ 53.200** (> cupo) y tiene planillas vencidas: el despacho se crea con dos advertencias: CUPO_SUPERADO «El despacho supera el cupo de crédito del comerciante.» y PLANILLA_VENCIDA «El comerciante tiene planillas vencidas.»; la pantalla las muestra en el aviso «Despacho registrado con alerta de crédito». El cupo se compara con la deuda que ya tiene el comerciante (deuda > cupo), no con el valor del despacho nuevo. Si abona **$ 25.000**, se aplica primero a la planilla más antigua y la deuda baja a **$ 28.200**.

Nota: `total_ganancia` sigue siendo lo que se cobra al comerciante (ingreso del canal comerciantes en los reportes); `ganancia_comerciante` es lo que gana él. Con MARGEN, `total_ganancia` es igual al cálculo de la Iteración 2.

---

## Módulo Catálogo y Proveedores Multimarca (RF63, RF64)

### RF63 — Proveedores por distribuidora
#### Casos de aceptación (tarea 210, FP-15 §4.3)
| ID | Caso de prueba | Contexto | Datos de entrada | Criterios de aceptación | Resultado esperado |
|----|----------------|----------|------------------|-------------------------|--------------------|
| CP-44 | Gestión de proveedores y aislamiento entre distribuidoras<br>*Registrar, editar, activar y desactivar proveedores propios de B; validar duplicado de NIT, bloqueo de campos inválidos, aislamiento frente a Mágico Sabor y restricción de acceso para Ventas.* | La distribuidora B aún no tiene proveedores propios; Mágico Sabor solo tiene a Nutresa. | Encargado Inv. B (/inventarios/proveedores):<br>1. Crear «Distribuciones Andina S.A.S» (NIT 900123456, Carlos Rojas, tel. 3000000001, 2 días hábiles, mín. $ 100.000).<br>2. Crear «Lácteos del Norte Ltda» (NIT 900654321, Rosa Pérez, 1 día hábil, mín. $ 50.000).<br>3. Editar Andina (3 días hábiles, mín. $ 150.000); desactivar Lácteos del Norte, revisar /inventarios/generar-pedido y reactivarla.<br>4. Intentos inválidos: repetir NIT 900123456; tiempo -1, monto -5.000 o sin nombre.<br>Admin Mágico Sabor: abrir /inventarios/proveedores.<br>Encargado Ventas B: intentar abrir /inventarios/proveedores. | • El sistema permite registrar, editar y gestionar proveedores asociados exclusivamente a la distribuidora activa, mostrando su NIT, tiempo de entrega, monto mínimo y estado.<br>• Los indicadores del módulo (proveedores activos y tiempo de entrega promedio) se actualizan dinámicamente al crear o modificar registros.<br>• Cada distribuidora mantiene el aislamiento total de sus proveedores frente a otras organizaciones, bloqueando duplicados, datos inválidos y el acceso a roles no autorizados. | El sistema registra el nuevo proveedor asociado, lo muestra activo en el listado con su NIT, tiempo de entrega y monto mínimo, y actualiza los indicadores superiores de proveedores activos y entrega promedio. |
| CP-46 | Pedido por proveedor con tiempo de entrega y monto mínimo<br>*Generar pedidos para un único proveedor mostrando su tiempo de entrega y advirtiendo, sin bloquear, cuando el total es inferior al monto mínimo.* | Con los productos de CP-45 se generan pedidos a Distribuciones Andina (3 días hábiles y monto mínimo de $ 150.000). | Usuario / Rol: Ayde Arévalo (Gerente General de Mágico Sabor) en /inventarios/generar-pedido.<br>Visualizar los proveedores activos disponibles: colombina (Mínimo $1.000, Entrega 2 días hábiles) y Nutresa (Mínimo $0, Entrega 1 día hábil).<br>Seleccionar el proveedor Nutresa y revisar el pedido base sugerido automáticamente por stock mínimo (16 productos / 30 unidades, total $ 1.196.967, entrega estimada 30/11/2026 - 1 día hábil),<br>confirmar el botón «Generar pedido». | • Al seleccionar un proveedor activo, el sistema filtra únicamente los productos asociados a este y visualiza su tiempo de entrega en días hábiles y monto mínimo de compra.<br>• El módulo calcula automáticamente las cantidades sugeridas según el stock mínimo y totaliza el pedido para un único proveedor.<br>• Cuando el valor total del pedido es inferior al monto mínimo configurado, el sistema muestra una advertencia informativa sin bloquear su generación.<br>• Cada pedido queda asociado a un solo proveedor. | Al elegir un proveedor, el sistema filtra exclusivamente sus productos, muestra su tiempo de entrega en días hábiles y monto mínimo, y calcula el subtotal y total del pedido sugerido. |

#### Casos complementarios (API y negativos)
| ID | Caso de prueba | Tipo | Precondición | Pasos | Resultado esperado |
|----|----------------|------|--------------|-------|--------------------|
| CP-63-01 | Registrar proveedor | Funcional | Gerente o Encargado de Inventarios de B | POST /api/proveedores con `nombre`, `nit`, `contactoNombre`, `telefono`, `correo`, `tiempoEntregaDias` 2, `diasHabiles` true y `montoMinimoPedido` 300.000 | 201; aparece en `/inventarios/proveedores`; fila PROVEEDOR_CREAR |
| CP-63-02 | Editar proveedor | Funcional | CP-63-01 ejecutado | PUT /api/proveedores/{id} cambiando el tiempo de entrega | 200 y valor nuevo; fila PROVEEDOR_EDITAR |
| CP-63-03 | Desactivar y activar | Funcional | CP-63-01 ejecutado | PATCH /api/proveedores/{id}/activar?activo=false y luego PATCH …/activar | Cambia el estado; el inactivo no se ofrece al crear productos; fila PROVEEDOR_ACTIVAR |
| CP-63-04 | Datos inválidos | Funcional | — | POST sin nombre; sin tiempo de entrega o sin monto mínimo; con tiempo de entrega o monto negativos; con un NIT ya registrado; GET con Encargado de Ventas | 400; 400 (son obligatorios); 400; 409 «Ya existe un proveedor con ese NIT»; 403 |
| CP-63-05 | Proveedor de otra distribuidora | Aislamiento | Proveedor de A | GET y PUT por id con el token de B | 404 |
| CP-63-06 | Recomendación con tiempo de entrega por proveedor | Integración | Productos de B con Distribuciones Andina (3 días hábiles) y Lácteos del Norte (1 día no hábil) | POST /api/recomendaciones | El punto de reorden usa el tiempo de entrega de cada proveedor en días hábiles; Nutresa de Mágico Sabor usa 1 día hábil (el ejemplo de RF54 de FP-15 §2.10.6 se ajusta a este valor) |
| CP-63-07 | Un pedido por proveedor | Integración | Recomendación de CP-63-06 con aprobados de los dos proveedores | POST /api/recomendaciones/{id}/pedido | Se crea un pedido por proveedor |
| CP-63-08 | Pedido bajo el monto mínimo | Funcional | Distribuciones Andina con mínimo $ 150.000 | Generar un pedido de 5 cajas de Gaseosa Cola ($ 72.000); luego uno de 13 cajas de Gaseosa Cola y 2 de Agua Mineral ($ 204.000) | El de $ 72.000 se crea y la respuesta trae `advertenciaMontoMinimo`; la pantalla muestra el aviso (no se bloquea). El de $ 204.000 se crea sin aviso |

### RF64 — Catálogo multimarca, categorías y unidades
#### Casos de aceptación (tarea 210, FP-15 §4.3)
| ID | Caso de prueba | Contexto | Datos de entrada | Criterios de aceptación | Resultado esperado |
|----|----------------|----------|------------------|-------------------------|--------------------|
| CP-45 | Catálogo multimarca con categorías propias y conversión de unidades<br>*Crear categorías propias y productos con SKU, marca, proveedor y factor de conversión en B; validar filtros, aislamiento de categorías y rechazo de duplicados.* | Con los proveedores de CP-44 y las unidades base de B (UN, CJ, BOL), se parametrizan categorías y productos multimarca. | Usuario / Rol: Ayde Arévalo (Gerente General de Mágico Sabor) en /inventarios/catalogo.<br>Consultar el catálogo existente de Mágico Sabor.<br>Pulsar + Nuevo Producto para desplegar el formulario Registrar Nuevo Producto (con campos para Nombre, SKU propio, Código del proveedor, Proveedor, Marca, Categoría propia + Crear, Unidad de compra, Factor y Unidad de venta) y cerrarlo sin guardar registros nuevos. | • El sistema permite parametrizar y consultar el catálogo multimarca de la distribuidora filtrado por categorías propias y proveedores.<br>• El formulario de registro de productos habilita la creación de categorías propias, asignación de marca y proveedor, definición de códigos SKU y configuración de unidades de compra/venta con su factor de conversión.<br>• Se garantiza el aislamiento del catálogo por distribuidora y la validación de integridad para rechazar SKU o categorías duplicadas y factores inválidos. | El sistema lista los productos filtrables por categorías propias de la distribuidora y despliega el formulario de registro con soporte para creación de categorías (+ Crear), marca, proveedor y factores de conversión de unidades. |

#### Casos complementarios (API y negativos)
| ID | Caso de prueba | Tipo | Precondición | Pasos | Resultado esperado |
|----|----------------|------|--------------|-------|--------------------|
| CP-64-01 | Crear producto multimarca | Funcional | Proveedor activo de B | POST /api/catalogo/productos con SKU, marca, proveedor, categoría, costo, precio, unidad base y factor 24 (`factores`) | 201; se ve en `/inventarios/catalogo`; fila PRODUCTO_CREAR |
| CP-64-02 | SKU repetido | Funcional | CP-64-01 ejecutado | Crear otro producto con el mismo SKU en B | 409 «El SKU ya está registrado en el catálogo» (sin SKU se usa el código técnico) |
| CP-64-03 | Crear categoría y unidad propias | Funcional | — | POST /api/categorias «Bebidas» (luego repetido y sin nombre); GET y POST /api/unidades | Categoría 201 y solo en B; repetida → 409; sin nombre → 400; Encargado de Ventas → 403 al crear. Una distribuidora recién aprovisionada ya trae las unidades UN, CJ y BOL |
| CP-64-04 | Editar producto | Funcional | CP-64-01 ejecutado | Cambiar proveedor, categoría y factor | Se guardan los valores nuevos |
| CP-64-05 | Venta con factor de conversión | Integración | Entrada de 2 cajas (factor 24 = 48 unidades) | Vender 30 unidades | El inventario queda en 18 unidades |
| CP-64-06 | Producto en la landing | Integración | CP-64-01 ejecutado | Abrir `/tienda/:subdominio` de B | El producto aparece en su categoría propia |
| CP-64-07 | Categorías migradas de Mágico Sabor | Regresión | V10 aplicada | GET /productos/conos, /familiares, /paletas y landing de `magicosabor` | Agrupan igual que antes de V10 |
| CP-64-08 | Producto o categoría de otra distribuidora | Aislamiento | Producto, categoría, proveedor y unidad de A | Con el token de B: PUT /api/catalogo/productos/{id} y PATCH …/{id}/activar sobre el producto de A; POST /api/catalogo/productos con `categoriaId`, `proveedorId` o `unidadBaseId` de A; GET /api/catalogo/productos y GET /api/categorias | 404 «Producto no encontrado», «Categoría no encontrada», «Proveedor no encontrado» o «Unidad de medida no encontrada», sin guardar; los GET solo listan lo de B (categorías y catálogo no tienen GET por id) |
| CP-64-09 | Cuota de productos alcanzada | Cuotas | B con 3 productos y Plan Mini (máx. 3) | Crear el 4.º producto y reactivar un producto inactivo (PATCH /api/catalogo/productos/{id}/activar) | 409 «Cuota del plan alcanzada» en ambos; no se guarda |

---

## Módulo Políticas de Crédito y Liquidación (RF65, RF66)

### RF65 — Política de crédito por comerciante
El crédito de la venta rural queda fuera de alcance (FP-15, decisión D2); no se prueba.

#### Casos de aceptación (tarea 210, FP-15 §4.3)
| ID | Caso de prueba | Contexto | Datos de entrada | Criterios de aceptación | Resultado esperado |
|----|----------------|----------|------------------|-------------------------|--------------------|
| CP-49 | Política de crédito, bloqueo de despacho, abono y prórroga<br>*Definir una excepción de crédito para Juan, validar bloqueos de despacho con BLOQUEAR, registrar abono, despachar con alerta en SOLO_ALERTA y prorrogar una fecha límite.* | Tras CP-48, Juan debe $ 53.200 en 2 planillas vencidas ($ 30.000 anterior y $ 23.200 de CP-48). Política inicial de Mágico Sabor: cupo $ 50.000, plazo 0 días, SOLO_ALERTA. | Usuario / Rol: Ayde Arévalo (Gerente General de Mágico Sabor).<br>En /ajustes/liquidacion (1. Política de crédito por defecto): revisar los parámetros generales (Cupo máximo de crédito: $ 50000, Plazo máximo de pago: 0 días, política ante vencimiento: Permitir despacho con alerta).<br>En /ventas/comerciantes: ingresar a la opción Crédito del comerciante Jose Javier Santa Maria Uribe (deuda actual $0, cupo disponible $50.000, planillas vencidas 0) y alternar entre Usar política por defecto y Personalizar<br>Encargado Ventas: ejecutar el despacho de 10 unidades.<br>Admin: prorrogar la fecha límite de la planilla de $ 23.200 (+3 días) con motivo «Acuerdo de pago». | • El sistema permite definir una política de crédito general por distribuidora (cupo máximo, plazo y comportamiento ante vencimiento) y configurar excepciones personalizadas por comerciante.<br>• Durante el proceso de despacho, el sistema evalúa el estado crediticio del comerciante para bloquear la operación o permitirla con alerta según la política configurada.<br>• Permite consultar el historial de deuda, registrar abonos aplicados a las planillas pendientes y otorgar prórrogas justificadas de vencimiento. | El sistema permite definir una política de crédito general por distribuidora y personalizar condiciones específicas de cupo, plazo y política ante vencimiento (bloquear o alertar) por comerciante, visualizando saldos y abonos. |

#### Casos complementarios (API y negativos)

| ID | Caso de prueba | Tipo | Precondición | Pasos | Resultado esperado |
|----|----------------|------|--------------|-------|--------------------|
| CP-65-01 | Definir política | Funcional | Gerente de B; comerciante registrado | PUT /api/credito/politica {cupo: 50000, plazoDias: 0, politica: SOLO_ALERTA} (política de la distribuidora, pantalla `/ajustes/liquidacion`); luego PUT /api/comerciantes/{id}/credito {cupo: 50000, plazoDias: 0, politica: BLOQUEAR} (excepción del comerciante) | 200; la sección Crédito del comerciante muestra cupo, plazo, política y deuda actual |
| CP-65-02 | Valores inválidos | Funcional | — | PUT con cupo o plazo negativos | 400 |
| CP-65-03 | Despacho que supera el cupo | Funcional | Comerciante con política BLOQUEAR y deuda mayor que el cupo (p. ej. $ 53.200 con cupo $ 50.000) o con planillas vencidas | Crear un despacho desde la planilla del día (`/ventas/comerciantes/:id/planilla-hoy`) | 409 {error, codigo: CREDITO_BLOQUEADO, deuda, cupo, planillasVencidas, advertencias}; la planilla no se crea y la pantalla muestra el aviso «Despacho bloqueado» con los motivos |
| CP-65-04 | Planilla vencida con alerta | Funcional | Comerciante con política SOLO_ALERTA y planilla vencida | Crear un despacho | Se crea y la respuesta trae advertencias [{codigo y tipo: CUPO_SUPERADO \| PLANILLA_VENCIDA, mensaje}]; la planilla del día muestra el aviso «Despacho registrado con alerta de crédito» |
| CP-65-05 | Deuda y cupo disponible del comerciante | Funcional | Comerciante con deuda menor que el cupo | Abrir la vista de crédito (`/ventas/comerciantes/:id/credito`) y luego crear un despacho | La vista muestra deuda actual, cupo disponible (cupo − deuda) y planillas vencidas; mientras la deuda no pase el cupo y no haya vencidas, el despacho se crea sin aviso (no hay aviso previo de «cerca del cupo») |
| CP-65-06 | Rol sin permiso | Funcional | Encargado de Ventas de B | PUT /api/credito/politica y PUT /api/comerciantes/{id}/credito | 403 (puede consultar con GET) |
| CP-65-07 | Política de otra distribuidora | Aislamiento | Comerciante de A | GET y PUT con el token de B | 404 |
| CP-65-08 | Cambio de política auditado | Auditoría | CP-65-01 ejecutado | Consultar `/api/plataforma/auditoria` filtrando por B | Fila con acción CREDITO_POLITICA_CAMBIAR |
| CP-65-09 | Política por defecto | Funcional | Comerciante sin excepción | GET /api/comerciantes/{id}/credito | Política efectiva = la de la distribuidora (cupo $ 50.000, plazo 0, SOLO_ALERTA) |
| CP-65-10 | Abono | Funcional | Ejemplo 3.3 (deuda $ 53.200) | POST /api/comerciantes/{id}/abonos con $ 25.000 como Gerente; repetir como Encargado de Ventas | 201; se aplica a la planilla más antigua; deuda $ 28.200; fila ABONO_REGISTRAR con comerciante y valor. Un abono mayor que la deuda → 400 «El abono supera la deuda actual»; Encargado de Ventas → 403 (los abonos son solo del Gerente) |
| CP-65-11 | Prórroga de fecha límite | Funcional | Planilla liquidada, vencida y con saldo | PATCH /api/planillas/{id}/fecha-limite {fechaLimitePago, motivo} como Gerente | 200; la planilla deja de contar como vencida; fila PLANILLA_CAMBIAR_FECHA_LIMITE. Sin motivo → 400; fecha igual o anterior a la actual → 400; más de 15 días adicionales → 400; planilla sin liquidar → 409; Encargado de Ventas → 403 |
| CP-65-12 | Quitar la excepción del comerciante | Funcional | Comerciante con excepción (CP-65-01) | DELETE /api/comerciantes/{id}/credito y luego GET | Vuelve a la política de la distribuidora; fila CREDITO_POLITICA_CAMBIAR |

### RF66 — Esquema de liquidación y planilla diaria
#### Casos de aceptación (tarea 210, FP-15 §4.3)
| ID | Caso de prueba | Contexto | Datos de entrada | Criterios de aceptación | Resultado esperado |
|----|----------------|----------|------------------|-------------------------|--------------------|
| CP-48 | Esquema de liquidación y cierre bloqueado de planilla diaria<br>*Verificar los cálculos bajo COMISION, TARIFA_FIJA y MARGEN, validar bloqueos en formulario y liquidar la planilla comprobando que queda cerrada e inmutable.* | Mágico Sabor opera con MARGEN. Juan tiene abierta la planilla de ayer (24 Aloha Paleta Niveles y 14 Jet Paleta Vainilla). | Usuario / Rol: Ayde Arévalo (Gerente General de Mágico Sabor) en /ajustes/liquidacion (Parámetros > Liquidación y crédito).<br>Verificar el esquema activo en la sección 2. Tipo de esquema: Margen por producto (vigente desde 24/11/2026), junto con las alternativas Comisión porcentual y Tarifa fija.<br>Revisar el módulo Vista previa (Simulación) con 15 unidades de Paleta de ejemplo (PVP $2.000, P. Comerciante $1.600) revisar la planilla cerrada y volver a MARGEN. | • El sistema permite configurar el esquema de liquidación de la distribuidora (margen por producto, comisión porcentual o tarifa fija) y simular el cálculo de ganancia del comerciante y monto a cobrar.<br>• Al liquidar una planilla diaria, el sistema aplica el esquema vigente, calcula saldos pendientes y valida rangos numéricos en devoluciones y efectivo.<br>• Una vez confirmada la liquidación, la planilla queda cerrada e inmutable frente a cambios posteriores de esquema o edición por usuarios. | El sistema permite parametrizar el esquema de liquidación de la distribuidora, calcula correctamente la ganancia del comerciante y el monto a cobrar según el esquema seleccionado, e indica el bloqueo inmutable al cerrar planillas. |

#### Casos complementarios (API y negativos)
| ID | Caso de prueba | Tipo | Precondición | Pasos | Resultado esperado |
|----|----------------|------|--------------|-------|--------------------|
| CP-66-01 | Configurar esquema | Funcional | Gerente de B | PUT /api/liquidacion/esquema con MARGEN, luego COMISION 18 % y luego TARIFA_FIJA 15.000; repetir con COMISION 0 o mayor que 100 y con TARIFA_FIJA negativa | 200 cada vez y fila ESQUEMA_LIQUIDACION_CAMBIAR; pantalla `/ajustes/liquidacion` muestra el vigente. Comisión fuera de (0, 100] o tarifa negativa → 400 |
| CP-66-02 | Liquidar con MARGEN | Integración | Planilla del ejemplo 3.3; esquema MARGEN | Liquidar la planilla | Se cobra (`total_ganancia`) $ 103.200 y ganancia del comerciante $ 16.800 |
| CP-66-03 | Liquidar con COMISION | Integración | Misma planilla; esquema COMISION 18 % | Liquidar | Se cobra $ 98.400 y ganancia del comerciante $ 21.600 |
| CP-66-04 | Liquidar con TARIFA_FIJA | Integración | Misma planilla; TARIFA_FIJA 15.000 | Liquidar | Se cobra $ 105.000 y ganancia del comerciante $ 15.000 |
| CP-66-05 | Esquema por defecto | Regresión | Mágico Sabor sin esquema configurado | Liquidar una planilla | Mismo resultado que en la Iteración 2 |
| CP-66-06 | Planilla bloqueada | Funcional | Planilla liquidada | Intentar editarla | Rechazado; la planilla queda bloqueada |
| CP-66-07 | Rol sin permiso | Funcional | Encargado de Ventas de B | PUT /api/liquidacion/esquema | 403 |
| CP-66-08 | Esquema de otra distribuidora | Aislamiento | Esquemas distintos en A y B | GET /api/liquidacion/esquema con cada token | Cada una ve solo el suyo |
| CP-66-09 | Liquidación auditada | Auditoría | CP-66-02 ejecutado | Consultar la auditoría | Fila PLANILLA_LIQUIDAR |
| CP-66-10 | Efectivo recibido parcial | Funcional | Planilla del ejemplo 3.3; esquema MARGEN | Liquidar con `efectivoRecibido` 80.000; repetir sin `efectivoRecibido`; repetir con un valor mayor que el total y con uno negativo | Saldo $ 23.200 y `fecha_limite_pago` = fecha de la planilla + plazo (plazo 0: el mismo día de la planilla). Sin `efectivoRecibido` se toma igual al total cobrado: saldo 0 y sin fecha límite. Mayor que el total o negativo → 400 |
| CP-66-11 | Producto sin precio al público | Funcional | Planilla con un producto sin precio al público; esquema MARGEN | Liquidar la planilla | Ganancia 0 en ese ítem, el monto cobrado no cambia y la respuesta trae `advertencias` [{codigo y tipo: SIN_PRECIO_PUBLICO, mensaje}] |

---

## Módulo Exportación de Pedidos y Reportes (RF67, RF68)

### RF67 — Plantilla de exportación por proveedor
#### Casos de aceptación (tarea 210, FP-15 §4.3)
| ID | Caso de prueba | Contexto | Datos de entrada | Criterios de aceptación | Resultado esperado |
|----|----------------|----------|------------------|-------------------------|--------------------|
| CP-47 | Plantilla de exportación, homologación y descarga de pedido<br>*Configurar la plantilla y homologación de Andina, validar sus restricciones en pantalla y descargar los archivos Excel de Andina y Nutresa.* | Andina requiere su propio formato Excel y tiene el Pedido 2 de CP-46; Mágico Sabor usa la plantilla base de Nutresa. | Usuario / Rol: Ayde Arévalo (Gerente General de Mágico Sabor) en /inventarios/plantillas.<br>Seleccionar colombina (Sin plantilla / Por defecto) para revisar los modos de exportación (Generar filas y Rellenar catálogo), el patrón de nombre de archivo (Pedido_colombina_2026-11-27.xlsx) y el título (Formato de pedido masivo - Mágico Sabor).<br>Seleccionar Nutresa (Plantilla propia / Activa) para inspeccionar su configuración guardada (fila de encabezados 4, columnas Producto/SKU, Cantidad, Unidad de Medida) y la tabla de códigos de homologación (ej. Aloha Barra Ice Fresa = 1056673)<br>Revisar el Excel del pedido descargado. Encargado de Ventas: intentar abrir /inventarios/plantillas. | • El sistema permite parametrizar plantillas de exportación independientes por proveedor (formato estándar o plantilla personalizada) incorporando la identidad de la distribuidora.<br>• Permite gestionar una tabla de homologación de códigos SKU por proveedor para adaptar los productos al formato requerido en la descarga.<br>• La exportación genera el archivo Excel conforme a la estructura configurada, alertando sobre productos sin código homologado y restringiendo el módulo a roles sin permiso. | Cada pedido se descarga en el formato Excel de su proveedor, informando productos sin homologar y respetando permisos. |

#### Casos complementarios (API y negativos)
| ID | Caso de prueba | Tipo | Precondición | Pasos | Resultado esperado |
|----|----------------|------|--------------|-------|--------------------|
| CP-67-01 | Guardar plantilla | Funcional | Distribuciones Andina | PUT /api/proveedores/{id}/plantilla en modo GENERAR_FILAS con orden de columnas, encabezados y códigos de homologación | 200; vista previa en `/inventarios/plantillas` con las primeras filas; fila PLANTILLA_EXPORTACION_CAMBIAR en la auditoría |
| CP-67-02 | Plantilla sin columnas | Funcional | — | PUT de una plantilla GENERAR_FILAS sin columnas; sin modo; columna sin encabezado | 400 «Agrega al menos una columna a la plantilla»; 400; 400 |
| CP-67-09 | Vista previa sin guardar | Funcional | Distribuciones Andina | POST /api/proveedores/{id}/plantilla/vista-previa con una plantilla modificada y luego GET …/plantilla | Devuelve encabezados, filas y productos sin código; el GET sigue con la plantilla guardada |
| CP-67-10 | Códigos de homologación | Funcional | Productos de Distribuciones Andina | PUT /api/proveedores/{id}/homologaciones con códigos; repetir con el mismo código en dos productos y con un producto dos veces | 200; mismo código en dos productos → 409; producto repetido → 400; código vacío quita la homologación |
| CP-67-11 | Rol sin permiso | Funcional | Encargado de Ventas de B | GET y PUT /api/proveedores/{id}/plantilla | 403 (plantillas: Gerente y Encargado de Inventarios) |
| CP-67-03 | Pedido manual con plantilla | Integración | CP-67-01 ejecutado | Crear un pedido manual a Distribuciones Andina y abrir el Excel | Columnas en el orden y con los encabezados de la plantilla, y códigos de homologación |
| CP-67-04 | Pedido desde recomendación | Integración | CP-67-01 y CP-63-07 ejecutados | Abrir el Excel del pedido de Distribuciones Andina | Exportado con su plantilla |
| CP-67-05 | Pedido por voz | Integración | CP-67-01 ejecutado | Dictar un pedido de un producto de Distribuciones Andina y confirmar | El asistente infiere el proveedor de cada producto, lo dice en el resumen y genera un pedido por proveedor; el Excel usa su plantilla |
| CP-67-06 | Plantilla de Nutresa | Regresión | Nutresa en Mágico Sabor en modo RELLENAR_CATALOGO (`templates/catalogo.xlsx`, fila de encabezados 4) | Crear un pedido y abrir el Excel | Mismo Excel de hoy; `PedidoProveedorServiceExportarTest` en verde |
| CP-67-07 | Plantilla de otra distribuidora | Aislamiento | Proveedor de A | GET y PUT /api/proveedores/{id}/plantilla con el token de B | 404 |
| CP-67-08 | Producto sin código para el proveedor | Funcional | Producto sin código de homologación | Crear un pedido con ese producto | El pedido se exporta igual y la respuesta lista los productos sin código |

### RF68 — Reportes financieros en Excel y PDF
#### Casos de aceptación (tarea 210, FP-15 §4.3)
| ID | Caso de prueba | Contexto | Datos de entrada | Criterios de aceptación | Resultado esperado |
|----|----------------|----------|------------------|-------------------------|--------------------|
| CP-50 | Exportación de reportes financieros en Excel y PDF<br>*Descargar el reporte financiero en Excel y PDF con la identidad visual y secciones marcadas, validando bloqueos en pantalla y restricción por rol.* | Mágico Sabor cuenta con ventas, inversión y liquidaciones registradas entre el 01/11/2026 y el 27/11/2026. | Usuario / Rol: Ayde Arévalo (Gerente General de Mágico Sabor) en /reportes (Análisis de Rentabilidad).<br>Mantener seleccionado el período Mes (rango 01-27 nov. 2026) y las 4 secciones marcadas: Resumen, Inversión vs ingresos, Rentabilidad por canal y Top 5 comerciantes.<br>Pulsar Exportar PDF y abrir el archivo descargado | • El sistema permite filtrar indicadores financieros por rango de fechas y exportar reportes en formato Excel y PDF incluyendo únicamente las secciones seleccionadas.<br>• Los documentos generados conservan la identidad visual de la distribuidora (logotipo, nombre y color primario), paginación, pie institucional y consistencia exacta con los valores mostrados en pantalla.<br>• La interfaz valida la selección de secciones y rangos de fecha coherentes antes de habilitar la descarga, bloqueando el acceso a roles no autorizados. | El Gerente descarga Excel y PDF fieles a la pantalla y a la identidad de su distribuidora; las solicitudes inválidas y roles sin permiso se bloquean. |

#### Casos complementarios (API y negativos)
| ID | Caso de prueba | Tipo | Precondición | Pasos | Resultado esperado |
|----|----------------|------|--------------|-------|--------------------|
| CP-68-01 | Exportar a Excel | Funcional | Período con ventas y pedidos | Botón «Exportar Excel» (GET /api/reportes/financiero/excel?tipo=RANGO&fechaInicio&fechaFin; `tipo` = DIA, SEMANA, MES, ANIO o RANGO) | Descarga `reporte-financiero-{subdominio}-{desde}-{hasta}.xlsx` con las hojas «Resumen», «Inversión vs ingresos», «Rentabilidad por canal» y «Top 5 comerciantes», con los mismos valores de la pantalla Reportes |
| CP-68-02 | Exportar a PDF | Funcional | Mismo período | Botón «Exportar PDF» (GET /api/reportes/financiero/pdf) | Mismos valores que el Excel y la pantalla |
| CP-68-03 | Identidad en el encabezado | Funcional | Identidades distintas en A y B | Exportar en cada distribuidora | Logo, nombre y color de cada una |
| CP-68-04 | Período sin datos | Funcional | Período sin ventas | Exportar Excel y PDF | Archivos con valores en cero, sin 500 |
| CP-68-05 | Período inválido | Funcional | — | Exportar con inicio > fin | 400 |
| CP-68-06 | Rol sin permiso | Funcional | Encargado de Inventarios | GET …/excel y …/pdf | 403 |
| CP-68-07 | Datos de otra distribuidora | Aislamiento | Ventas en A y B | Exportar con el token de B | Solo datos de B |
| CP-68-08 | Secciones elegidas | Funcional | Período con datos | Exportar con `secciones=RESUMEN,TOP5_COMERCIANTES` (valores: RESUMEN, INVERSION_INGRESOS, RENTABILIDAD_CANAL, TOP5_COMERCIANTES) | Solo esos bloques, más el encabezado (que siempre va) |

---

## Módulo Panel y Gobierno de la Plataforma (RF69, RF70, RF71)

### RF69 — Panel del Superadministrador
#### Casos de aceptación (tarea 210, FP-15 §4.3)
| ID | Caso de prueba | Contexto | Datos de entrada | Criterios de aceptación | Resultado esperado |
|----|----------------|----------|------------------|-------------------------|--------------------|
| CP-51 | Panel de la plataforma con indicadores consolidados<br>*Consultar los indicadores consolidados de la plataforma y el detalle de cuotas por distribuidora sin exponer datos de negocio, bloqueando el acceso al Gerente.* | Mágico Sabor y B ya cuentan con operaciones registradas en los casos anteriores. | Superadministrador (/plataforma/panel):<br>1. Consultar período 01/11/2026 a 27/11/2026.<br>2. Cambiar a un período sin actividad (01/01/2027 a 31/01/2027).<br>3. Ingresar al detalle de B (/plataforma/distribuidoras/{id}).<br>Admin Mágico Sabor: intentar abrir /plataforma/panel. | • El sistema provee al Superadministrador un dashboard con indicadores consolidados del SaaS (distribuidoras por estado, usuarios registrados, volumen transaccional, almacenamiento y uso de IA) filtrables por período o rango de fechas.<br>• El desglose por distribuidora presenta únicamente métricas agregadas de consumo y cuotas sin exponer registros operativos internos del negocio.<br>• El acceso al panel global de plataforma está restringido exclusivamente al rol Superadministrador. | El Superadministrador visualiza métricas consolidadas y cuotas por distribuidora sin fugas de negocio, y el Gerente no puede acceder. |

#### Casos complementarios (API y negativos)
| ID | Caso de prueba | Tipo | Precondición | Pasos | Resultado esperado |
|----|----------------|------|--------------|-------|--------------------|
| CP-69-01 | Indicadores consolidados | Funcional | Superadministrador; A y B con datos | GET /api/plataforma/panel?desde&hasta y abrir `/plataforma/panel` | Distribuidoras por estado, usuarios activos por distribuidora, ventas y pedidos del período, almacenamiento, uso de IA y uso de cada cuota frente al límite del plan por distribuidora; incluye A y B |
| CP-69-02 | Cifras contra la base | Funcional | CP-69-01 ejecutado | Contar a mano en la base cada indicador | Coinciden; uso de IA = `comando_voz` con `metodo_clasificacion = LLM` |
| CP-69-03 | Período sin actividad | Funcional | — | GET con un período sin datos | Ventas y pedidos en cero, sin 500 |
| CP-69-04 | Gerente en el panel | Funcional | Gerente de A | Abrir `/plataforma/panel` y llamar al endpoint | 403 |
| CP-69-05 | Almacenamiento | Funcional | Archivos subidos antes y después de la Iteración 3 | GET /api/plataforma/panel | Cuenta solo los archivos registrados desde la Iteración 3 (los anteriores cuentan 0) |

### RF70 — Planes de suscripción y cuotas
#### Casos de aceptación (tarea 210, FP-15 §4.3)
| ID | Caso de prueba | Contexto | Datos de entrada | Criterios de aceptación | Resultado esperado |
|----|----------------|----------|------------------|-------------------------|--------------------|
| CP-52 | Creación, edición y asignación de planes de suscripción<br>*Crear, editar y asignar un plan con cuotas pequeñas a B, comprobar la visualización de uso frente a límites y validar duplicados y permisos.* | B tiene plan sin límites, 3 usuarios activos, 3 productos (CP-45) y 2 comerciantes activos. | Superadministrador:<br>1. En /plataforma/planes («Nuevo plan»), crear «Plan Mini» ($ 50.000/mes; máx. 3 usuarios, 3 productos, 2 comerciantes, 5 MB, 2 llamadas IA/mes).<br>2. Editar el precio mensual a $ 60.000 e intentar crear otro plan llamado «Plan Mini».<br>3. En el detalle de B (/plataforma/distribuidoras/{id}), asignar «Plan Mini» con motivo «Pruebas de cuotas».<br>Gerente de B: intentar abrir /plataforma/planes. | • El sistema permite al Superadministrador crear y configurar planes de suscripción definiendo precio mensual, descripción y cuotas operativas (usuarios, productos, comerciantes, almacenamiento y llamadas IA).<br>• Permite asignar o cambiar el plan de una distribuidora registrando el motivo del cambio y reflejando inmediatamente las nuevas cuotas sin eliminar registros existentes.<br>• El sistema valida nombres de planes únicos y restringe la administración de planes exclusivamente al Superadministrador. | El plan prueba se crea con sus cuotas parametrizadas, se lista en los planes configurados y, al asignarse a Distribuidora Sur, actualiza su suscripción y límites operativos visibles tanto en el detalle como en el listado general. |
| CP-53 | Control de cuotas del plan en operación y asistente de voz<br>*Verificar el bloqueo por cuota alcanzada en usuarios, productos, comerciantes y almacenamiento, el rechazo de archivos mayores a 5 MB y el respaldo del asistente de voz.* | B tiene asignado «Plan Mini» (CP-52) al límite en usuarios (3/3), productos (3/3) y comerciantes (2/2), con 5 MB de almacenamiento y 2 consultas de voz IA al mes. | Gerente de B: intentar crear un 4.º usuario y un 3.º comerciante.<br>Encargado Inv. B:<br>1. Intentar crear un 4.º producto (SKU JN-100).<br>2. Editando productos existentes, subir imágenes (≤ 5 MB) hasta superar los 5 MB del plan, y luego intentar subir una imagen de 6 MB.<br>3. Hacer 3 consultas de voz con «¿Qué me recomiendas pedir?».<br>Superadministrador: revisar el consumo de B en /plataforma/panel y su detalle. | • Al superar usuarios, productos, comerciantes o el total de 5 MB del plan, muestra el modal «Cuota del plan alcanzada» con uso/límite y no crea ni guarda nada.<br>• La imagen de 6 MB se rechaza por superar el máximo de 5 MB por archivo y no se guarda.<br>• Las 2 primeras consultas de voz usan el LLM y la 3.ª la atiende el clasificador de respaldo con un aviso encima de la respuesta, sin bloquear el asistente.<br>• El panel muestra 2 llamadas IA y el almacenamiento actualizado de B. | Todas las cuotas de «Plan Mini» se respetan sin guardar excedentes y la voz cambia al clasificador de respaldo con aviso al agotar las llamadas IA. |

#### Casos complementarios (API y negativos)
| ID | Caso de prueba | Tipo | Precondición | Pasos | Resultado esperado |
|----|----------------|------|--------------|-------|--------------------|
| CP-70-01 | Crear plan | Funcional | Superadministrador | POST /api/plataforma/planes con nombre (máx. 30), descripción, precio mensual y cuotas de usuarios, productos, comerciantes, almacenamiento MB y llamadas IA/mes; una cuota vacía = sin límite | 201; aparece en `/plataforma/planes` |
| CP-70-02 | Editar plan | Funcional | CP-70-01 ejecutado | PUT /api/plataforma/planes/{id} | 200 y valores nuevos |
| CP-70-03 | Asignar plan | Funcional | Plan y distribuidora B | PATCH /api/plataforma/distribuidoras/{id}/plan {planId, motivo} y alta de una distribuidora con `planId` | El plan queda asignado y se ve en el detalle con el uso de cuotas. El mismo plan → 409; sin motivo → 400; plan inexistente → 404; `planId` inexistente en el alta → 400 |
| CP-70-04 | Cuota de usuarios | Cuotas | B con 3 usuarios activos contando al gerente titular, y plan de máx. 3 | Crear el usuario n.º 4; luego deshabilitar uno, crear otro y volver a habilitar el deshabilitado | 409 «Cuota del plan alcanzada» en el n.º 4 y en la rehabilitación; no se crea en Firebase ni en la base |
| CP-70-05 | Cuota de productos | Cuotas | Ver CP-64-09 | Crear el 4.º producto | 409 |
| CP-70-06a | Cuota de IA | Cuotas | Llamadas IA del mes en el límite (2 de Plan Mini) | Hacer una consulta por voz más | 200: la voz sigue funcionando con el clasificador de respaldo (OpenNLP) y `comando_voz.metodo_clasificacion` deja de ser LLM; no hay 409. La respuesta de `/api/voz/interpretar` trae `aviso` «Se alcanzó la cuota mensual de consultas de voz con IA. El asistente sigue con el reconocimiento básico.» y el asistente lo muestra encima de la respuesta |
| CP-70-06b | Cuota de almacenamiento | Cuotas | Plan Mini con 5 MB | Subir imágenes de 5 MB o menos (límite por archivo: `spring.servlet.multipart.max-file-size=5MB`) hasta que la siguiente haga pasar el total de 5 MB; luego una de 1 MB con espacio libre | La que hace pasar los 5 MB → 409 CUOTA_PLAN_ALCANZADA (cuota ALMACENAMIENTO_MB, limite 5) y no se guarda; con espacio, 1 MB se sube y el uso de B aumenta 1 MB. Un archivo de más de 5 MB no llega a la cuota: 400 `{error: "El archivo supera el tamaño máximo de 5 MB por archivo.", codigo: "ARCHIVO_MUY_GRANDE"}` (`rf70/ArchivoMuyGrandeTest`) |
| CP-70-07 | Planes migrados | Regresión | V9 aplicada | Operar con Mágico Sabor | Sigue operando con el plan PILOTO migrado de su texto, sin límites (máximos nulos) |
| CP-70-08 | Gerente en planes | Funcional | Gerente de A | GET /api/plataforma/planes | 403 |
| CP-70-09 | Cambio de plan auditado | Auditoría | CP-70-03 ejecutado | Consultar la auditoría | Fila PLAN_ASIGNAR con plan anterior, nuevo y motivo |
| CP-70-10 | Cuota de comerciantes | Cuotas | B con 2 comerciantes activos y Plan Mini (máx. 2) | Crear el 3.º; luego desactivar uno, crear otro y volver a activar el desactivado (PATCH /api/comerciantes/{id}/estado) | 409 en el 3.º y en la reactivación; no se guarda |
| CP-70-11 | Cuerpo del 409 | Cuotas | CP-70-04 | Revisar la respuesta y la pantalla | `{error: "Cuota del plan alcanzada: usuarios (3 de 3).", codigo: "CUOTA_PLAN_ALCANZADA", cuota: "USUARIOS", limite: 3, usado: 3}` (en ALMACENAMIENTO_MB, `limite` y `usado` en MB), como el ejemplo de FP-15 §2.16.2; la pantalla muestra «Cuota del plan alcanzada: usuarios (3 de 3). Contacta al Superadministrador para cambiar de plan.» |
| CP-70-12 | Validaciones del plan | Funcional | Plan existente con distribuidoras | Crear un plan con nombre repetido; con cuota o precio negativo; borrar un plan con distribuidoras | Nombre repetido → 409; cuota o precio negativo → 400; borrar un plan con distribuidoras → 409 |
| CP-70-13 | Bajar a un plan menor | Funcional | B con más usuarios que el límite del plan nuevo | Asignar a B un plan con menos usuarios de los que tiene | Se asigna; la respuesta y el detalle de PLAN_ASIGNAR traen `cuotasExcedidas`; no se deshabilita nada; las altas nuevas responden 409 |

### RF71 — Log de auditoría
#### Casos de aceptación (tarea 210, FP-15 §4.3)
| ID | Caso de prueba | Contexto | Datos de entrada | Criterios de aceptación | Resultado esperado |
|----|----------------|----------|------------------|-------------------------|--------------------|
| CP-54 | Registro y consulta del log de auditoría<br>*Consultar y filtrar el log de auditoría verificando los campos de trazabilidad, el registro del acceso bloqueado y la exclusividad de acceso para el Superadministrador.* | Tras ejecutar CP-44 a CP-53 hay operaciones críticas registradas en Mágico Sabor, B y plataforma, más el intento de ingreso de la gerente de Helados Prueba (INACTIVO). | Superadministrador (/plataforma/auditoria):<br>1. Revisar el listado precargado del mes en curso (más reciente primero).<br>2. Filtrar por: distribuidora B; acción «Cambio de plan»; acción «Acceso bloqueado»; usuario Encargado de Inventarios de B; y rango de fechas del día de pruebas.<br>3. Intentar seleccionar un rango con fecha inicial posterior a la final.<br>Admin Mágico Sabor: intentar abrir /plataforma/auditoria. | • Muestra las operaciones exitosas ejecutadas (proveedores, productos, plantilla, esquema, liquidación, crédito, abono, prórroga, planes y sesiones) con fecha/hora, IP, distribuidora (o «Plataforma (global)»), usuario/rol y detalle sin contraseñas.<br>• Cada filtro muestra únicamente las filas que cumplen la condición.<br>• El intento de Helados Prueba aparece como «Acceso bloqueado» con estado inactivo/archivado; las operaciones de negocio rechazadas (duplicados, crédito bloqueado, cuotas) no generan fila.<br>• El rango invertido se bloquea en pantalla y el Gerente es redirigido a /no-autorizado. | El log registra cada operación crítica exitosa y los eventos de seguridad con trazabilidad completa, filtros funcionales y acceso exclusivo del Superadministrador. |

#### Casos complementarios (API y negativos)
| ID | Caso de prueba | Tipo | Precondición | Pasos | Resultado esperado |
|----|----------------|------|--------------|-------|--------------------|
| CP-71-01 | Operaciones de usuarios auditadas | Auditoría | Gerente de B | Crear, editar, deshabilitar y habilitar un usuario | Filas USUARIO_CREAR, USUARIO_EDITAR, USUARIO_DESHABILITAR y USUARIO_HABILITAR con fecha_hora, ip, tenant_id, usuario_id, rol, accion, entidad, entidad_id y detalle (JSON) |
| CP-71-02 | Aprovisionamiento y cambio de estado auditados | Auditoría | Superadministrador | Registrar una distribuidora, pasarla a «Suspendido por mora» y reactivarla | Filas DISTRIBUIDORA_APROVISIONAR y DISTRIBUIDORA_CAMBIAR_ESTADO; tenant_id vacío en las acciones del Superadministrador |
| CP-71-03 | Operación fallida | Auditoría | Cuota alcanzada (CP-70-04) | Intentar crear el usuario | No queda fila de operación exitosa |
| CP-71-04 | Consulta con filtros | Funcional | Filas de A y B | GET /api/plataforma/auditoria con filtros distribuidora, usuario, desde, hasta y acción; pantalla `/plataforma/auditoria` | Solo las filas que cumplen el filtro, paginadas; GET /api/plataforma/auditoria/acciones y /auditoria/usuarios llenan los filtros |
| CP-71-05 | Gerente en auditoría | Funcional | Gerente de A | GET /api/plataforma/auditoria | 403 |
| CP-71-06 | Seguridad auditada | Auditoría | Usuario de B; distribuidora suspendida | Iniciar (POST /api/auth/verificar) y cerrar sesión (POST /api/auth/cerrar-sesion), cambiar la contraseña, intentar entrar con una distribuidora suspendida y llamar con un token inválido | Filas SESION_INICIAR, SESION_CERRAR, CONTRASENA_CAMBIAR (el detalle no trae la contraseña), ACCESO_BLOQUEADO (403) y TOKEN_INVALIDO (401) |
| CP-71-07 | Otras acciones | Auditoría | Gerente de B y Superadministrador | Crear un producto, reenviar el acceso al gerente y cambiar la identidad visual | Filas PRODUCTO_CREAR, DISTRIBUIDORA_REENVIAR_ACCESO e IDENTIDAD_ACTUALIZAR. La lista completa de acciones es la de `gobierno/AccionAuditoria.java` (26 códigos, la misma que devuelve /auditoria/acciones) |
| CP-71-08 | Rango de fechas inválido | Funcional | Superadministrador | GET /api/plataforma/auditoria con desde > hasta | 400 |

---

## Aislamiento entre distribuidoras

Se ejecuta con los Gerentes de A y B (tarea 213). Base automatizada: `src/test/java/com/gelox/backend/tenant/AislamientoTenantTest.java`. Cualquier fuga es severidad **crítica**. Los casos por RF (CP-63-05, CP-64-08, CP-65-07, CP-66-08, CP-67-07, CP-68-07) se resumen en esta matriz.

| ID | Caso de prueba | Tipo | Precondición | Pasos | Resultado esperado |
|----|----------------|------|--------------|-------|--------------------|
| CP-TEN-13 | Matriz de recursos nuevos | Aislamiento | Recursos de A creados | Con el token de B sobre recursos de A: GET y PUT /api/proveedores/{id}; GET y PUT …/{id}/plantilla, POST …/plantilla/vista-previa y PUT …/homologaciones; PUT /api/catalogo/productos/{id} (los factores van dentro del producto) y POST con la categoría, el proveedor o la unidad de A; GET, PUT y DELETE /api/comerciantes/{id}/credito y POST …/abonos; POST /api/planillas/{id}/liquidar y PATCH …/fecha-limite. El esquema de liquidación no tiene id: GET /api/liquidacion/esquema con el token de B devuelve el de B (CP-66-08) | 404 en todos |
| CP-TEN-14 | Listados | Aislamiento | A y B con datos | Listar proveedores, categorías y productos con cada token | Cada una ve solo lo propio |
| CP-TEN-15 | Reportes exportados | Aislamiento | Ventas en A y B | Exportar el reporte financiero con cada token | Solo datos propios |
| CP-TEN-16 | Gobierno fuera del alcance del Gerente | Aislamiento | — | Gerente de B en `/api/plataforma/panel`, `/planes` y `/auditoria` | 403 |

(La numeración CP-TEN continúa la de `QA_Plan_IT2.md`, que llega a CP-TEN-12.)

---

## Cruces entre módulos (integración)

| ID | Caso de prueba | Tipo | Precondición | Pasos | Resultado esperado |
|----|----------------|------|--------------|-------|--------------------|
| INT-01 | Venta con categoría y unidad nuevas | Integración | CP-64-01 ejecutado | Ver CP-64-05 | Descuenta bien el inventario según el factor |
| INT-02 | Recomendación con dos proveedores | Integración | Datos 3.2 | Ver CP-63-06 y CP-63-07 | Usa el tiempo de entrega de cada proveedor y genera un pedido por proveedor |
| INT-03 | Liquidación con el esquema configurado | Integración | Planilla del ejemplo 3.3 | Ver CP-66-02 a CP-66-04 | Valores de la tabla 3.3 (FP-15 §2.17.4) |
| INT-04 | Pedido por voz con plantilla | Integración | CP-67-01 ejecutado | Ver CP-67-05 | Se exporta con la plantilla de su proveedor |
| INT-05 | Despacho a comerciante bloqueado | Integración | Ver CP-65-03 | Crear el despacho desde la planilla del día (`/ventas/comerciantes/:id/planilla-hoy`) | La planilla no se crea y la pantalla muestra el aviso «Despacho bloqueado» |
| INT-06 | Cuota y auditoría juntas | Integración | Plan de máx. 3 usuarios con el gerente titular + 1 usuario | Crear el usuario n.º 3 (permitido) y el n.º 4 (bloqueado) | Fila de auditoría solo para el n.º 3 |

Responsables: INT-01 a INT-04 Daniela Garcia Peñaranda (212), INT-05 Angie Nikol Ortiz Amaya (211), INT-06 Juan Sebastián Guerrero Bautista (213).

---

## Regresión (RF46–RF62)

| ID | Caso de prueba | Tipo | Precondición | Pasos | Resultado esperado |
|----|----------------|------|--------------|-------|--------------------|
| CP-REG-05 | Suite backend completa | Regresión | Rama `main` | `./mvnw test` | 0 fallos (479 pruebas antes de la iteración más rf63 … rf71; en `develop` al 29/11 hay 663 métodos `@Test` en `src/test`) |
| CP-REG-06 | Pruebas tocadas por 188, 189, 190 y 194 | Regresión | — | Correr rf52, rf54 (con el ejemplo ajustado a 1 día hábil), rf56, voz/ y `PedidoProveedorServiceExportarTest` | 0 fallos |
| CP-REG-07 | API de la Iteración 2 | Regresión | Render | Ejecutar Postman `GELOX_IT2` y `GELOX_RF55_RF57` | Todas en verde |
| CP-REG-08 | Flujos en el navegador | Regresión | Render | Venta por voz, pedido por voz, recomendación de compras, cambio de estado de una distribuidora, landing `/tienda/:subdominio` y liquidación de una planilla de Mágico Sabor con MARGEN | Igual que en la Iteración 2; la liquidación da el mismo `total_ganancia` que antes |
| CP-REG-09 | Regresión tras las correcciones (222) | Regresión | Correcciones de 219 y 220 en `main` | Repetir CP-REG-05 a CP-REG-08 | 0 fallos nuevos |

---

## Resultados de los casos de aceptación

Fuente: `Casos_de_Prueba_Funcionales_RF63_RF71_reducido.docx` (FP-15 §4.3).

| ID | RF | Planeado por | Planeación | Ejecutado por | Verificado por | Ejecución | Resultado obtenido | Observaciones | Evidencia |
|----|----|--------------|------------|---------------|----------------|-----------|--------------------|---------------|-----------|
| CP-44 | RF63 | Israel Bulla Rey | 25/11/2026 | Zharick Nicole Hernandez | Ayde Arevalo | 27/11/2026 | **Aprobado.** El sistema muestra la notificación «Proveedor registrado», incorpora a colombina (NIT 901.111.222, entrega 2 días, monto mín. $1.000, estado Activo) junto a Nutresa, y actualiza los indicadores a 2 proveedores activos y 1,5 días de entrega promedio. | Ejecutado con datos de Mágico Sabor: se registró el proveedor de ejemplo colombina en lugar de los proveedores de la distribuidora B. | 2026-11-27 14-26-31.mkv(0:16) |
| CP-45 | RF64 | Israel Bulla Rey | 25/11/2026 | Zharick Nicole Hernandez | Ayde Arevalo | 27/11/2026 | **Aprobado.** El catálogo carga las categorías y productos parametrizados de Mágico Sabor y el modal Registrar Nuevo Producto habilita todos los campos requeridos. | Ejecutado con datos de Mágico Sabor: se revisó su catálogo y el formulario de nuevo producto, sin guardar registros. | 2026-11-27 14-26-31.mkv(1:30) |
| CP-46 | RF63 | Israel Bulla Rey | 25/11/2026 | Zharick Nicole Hernandez | Ayde Arevalo | 27/11/2026 | **Aprobado.** Al seleccionar Nutresa, se listan únicamente sus 244 productos, se precargan las cantidades sugeridas de 16 referencias bajo stock mínimo y se muestra el resumen por $ 1.196.967 con entrega a 1 día hábil. | Ejecutado con datos de Mágico Sabor: pedido a Nutresa, que tiene monto mínimo $0, por lo que no aplica la advertencia de monto mínimo. | 2026-11-27 14-26-31.mkv(2:14) |
| CP-47 | RF67 | Israel Bulla Rey | 25/11/2026 | Zharick Nicole Hernandez | Ayde Arevalo | 27/11/2026 | **Aprobado.** Se verifica que Nutresa mantiene su plantilla propia activa con los códigos homologados y encabezado de Mágico Sabor, mientras colombina presenta la plantilla estándar lista para personalizar | Ejecutado con datos de Mágico Sabor: se revisaron las plantillas de Nutresa y colombina en lugar de la de Distribuciones Andina. | 2026-11-27 14-26-31.mkv(2:52) |
| CP-48 | RF66 | Israel Bulla Rey | 25/11/2026 | Zharick Nicole Hernandez | Ayde Arevalo | 27/11/2026 | **Aprobado.** El sistema muestra Margen por producto como esquema vigente y calcula correctamente en la vista previa un total vendido de $30.000, ganancia del comerciante de $6.000 y monto a cobrar de $24.000, mostrando el aviso de inmutabilidad de las planillas cerradas. | Ejecutado con datos de Mágico Sabor: se verificó el esquema MARGEN con la vista previa de 15 paletas en lugar de liquidar la planilla de Juan. | 2026-11-27 14-26-31.mkv (3:57) |
| CP-49 | RF65 | Israel Bulla Rey | 25/11/2026 | Zharick Nicole Hernandez | Ayde Arevalo | 27/11/2026 | **Aprobado (revisión de configuración).** Se comprueba la carga de la política por defecto ($50.000, 0 días, Permitir despacho con alerta) y la habilitación de campos personalizados en la ficha de crédito de Jose Javier Santa Maria Uribe, junto con los paneles de planillas con saldo y abonos. | Ejecutado con datos de Mágico Sabor: se revisó la configuración con el comerciante Jose Javier Santa Maria Uribe (deuda $0) en lugar de Juan. | 2026-11-27 14-26-31.mkv(5:17) |
| CP-50 | RF68 | Israel Bulla Rey | 25/11/2026 | Zharick Nicole Hernandez | Ayde Arevalo | 27/11/2026 | **Aprobado.** El PDF se descarga y abre correctamente con el logotipo y color rojo/vino de Mágico Sabor, mostrando las 4 secciones con valores exactos a la pantalla (Inversión total $0, Ingresos totales $4.310.500, Utilidad neta $4.310.500, canales Ventanilla $2.271.400 / 37,6%, Rural $572.400 / 36,8%, Comerciantes $1.466.700 / 27,8% y Top 5 comerciantes), paginación (Página 1) y marca Generado por GELOX. | — | 2026-11-27 14-26-31.mkv(6:25) |
| CP-51 | RF69 | Israel Bulla Rey | 25/11/2026 | Zharick Nicole Hernandez | Equipo RESET | 27/11/2026 | **Aprobado.** Al aplicar el rango 01/11/2026 – 27/11/2026, el panel actualiza las métricas: 4 distribuidoras, 9 usuarios registrados, $2,8 M en ventas registradas, 0 MB de almacenamiento y 133 usos de IA. La tabla Consumo por distribuidora muestra el agregado por tenant sin exponer datos operativos. | — | 2026-11-27 14-00-58.mkv(0:12) |
| CP-52 | RF70 | Israel Bulla Rey | 25/11/2026 | Zharick Nicole Hernandez | Equipo RESET | 27/11/2026 | **Aprobado.** El sistema muestra la notificación «Plan «prueba» creado» y lo incorpora a la tabla con $200.000/mes y sus cuotas. En el detalle de Distribuidora Sur, tras confirmar «Plan cambiado a «prueba». Las cuotas nuevas aplican de inmediato», el consumo actualiza sus topes y la vista general de distribuidoras actualiza la columna Plan a prueba. | Ejecutado con el plan de ejemplo «prueba» ($200.000/mes) asignado a Distribuidora Sur, en lugar de «Plan Mini». | 2026-11-27 14-00-58.mkv(1:12) |
| CP-53 | RF70 | Israel Bulla Rey | 25/11/2026 | Zharick Nicole Hernandez | Equipo RESET | 27/11/2026 | **Aprobado.** El sistema valida y bloquea la creación de usuarios, productos, comerciantes y cargas de archivos que superan las cuotas del plan asignado mediante alertas en pantalla sin guardar excedentes, y conmuta el asistente de voz al clasificador de respaldo con aviso previo al agotar las consultas de IA. | — | 2026-11-27 14-00-58.mkv(2:12) |
| CP-54 | RF71 | Israel Bulla Rey | 25/11/2026 | Zharick Nicole Hernandez | Equipo RESET | 27/11/2026 | **Aprobado.** El módulo registra y lista en orden cronológico inverso las operaciones críticas ejecutadas con trazabilidad completa (fecha, hora, distribuidora, usuario, rol, detalle e IP de origen). | — | 2026-11-27 14-00-58.mkv(2:57) |

Resumen: 11 de 11 casos aprobados, 0 fallidos, 0 bloqueados.

---

## Matriz de trazabilidad

Criterios de aceptación de HU-18 y HU-19 del FP-15 §1.2. Los casos de aceptación son los del documento de la tarea 210 y están en FP-15 §4.3.

| RF | Criterio de HU | Casos complementarios | Casos de aceptación (FP-15 §4.3) | Resultado 27/11 |
|----|----------------|-----------------------|----------------------------------|--------------------|
| RF63 | HU-19: varios proveedores por distribuidora, con contacto comercial, tiempo de entrega y monto mínimo de pedido | CP-63-01 … 08 | CP-44, CP-46 | Aprobado |
| RF64 | HU-19: catálogo multimarca con SKU propio, marca/proveedor, categoría, costos y precios | CP-64-01, 02, 04 | CP-45 | Aprobado |
| RF64 | HU-19: categorías propias por distribuidora | CP-64-03, 07 | CP-45 | Aprobado |
| RF64 | HU-19: unidades de medida y factores de conversión (compra al por mayor, venta fraccionada) | CP-64-05, 06 | CP-45 | Aprobado |
| RF65 | HU-19: cupo máximo, plazo máximo de pago y política ante vencimiento | CP-65-01 … 12 | CP-49 | Aprobado (revisión de configuración) |
| RF66 | HU-19: esquema de liquidación (margen por producto, comisión porcentual o tarifa fija) | CP-66-01 … 11 | CP-48 | Aprobado |
| RF66 | HU-19: generar y bloquear la planilla diaria aplicando el esquema | CP-66-02 … 06, 09 | CP-48 | Aprobado |
| RF67 | HU-19: diseñar y guardar plantillas (orden de columnas, encabezados, códigos de homologación) por proveedor | CP-67-01 … 11 | CP-47 | Aprobado |
| RF67 | HU-19: generar el archivo del pedido con la plantilla del proveedor al cerrar el pedido | CP-67-03 … 08 | CP-47 | Aprobado |
| RF68 | HU-19: reportes financieros en Excel y PDF; identidad en reportes exportables (cierra lo que quedó pendiente de RF60, decisión D6 de la IT2) | CP-68-01 … 08 | CP-50 | Aprobado |
| RF69 | HU-18 c5: dashboard con distribuidoras activas, usuarios, volumen transaccional, almacenamiento y llamadas a IA | CP-69-01 … 05 | CP-51 | Aprobado |
| RF70 | HU-18 c6: planes de suscripción y cuotas por distribuidora | CP-70-01 … 13 | CP-52, CP-53 | Aprobado |
| RF71 | HU-18 c7: log de auditoría con timestamp, IP, distribuidora y usuario de las operaciones de aprovisionamiento, estado y seguridad | CP-71-01 … 08 | CP-54 | Aprobado |
| Transversal | Aislamiento por tenant sobre catálogo, crédito, exportación y gobierno | CP-TEN-13 … 16 | CP-44, CP-45, CP-48, CP-51 | Aprobado |
| Transversal | Cruces entre módulos | INT-01 … 06 | CP-46, CP-47, CP-48 | Aprobado |
| Regresión | RF46–RF62 | CP-REG-05 … 09 | CP-01 … CP-43 como referencia | — |

---

## Criterios, métricas y severidad

### Criterios de entrada
- Hito 202 cumplido: merge `develop → main` (tarea 201) con `./mvnw test` en verde, `pnpm build` sin errores y colección `GELOX_IT3` revisada.
- V9 y V10 aplicadas en Supabase sin errores y respaldo tomado.
- Render desplegado sin variables `VITE_USAR_MOCK_*` en `true`.
- Distribuidora B, cuentas por rol y datos de la sección 3 creados.

### Criterios de salida
- 0 defectos críticos abiertos y 0 fugas entre distribuidoras.
- Cada criterio de aceptación de HU-18 (criterios 5–7) y HU-19 (RF63–RF68) con resultado aprobado y evidencia.
- Regresión 222 sin fallos nuevos.
- Acta de aceptación firmada por el cliente (hito 228) y sección FP-15 §4.3 escrita (hito 229).

### Métricas
| Métrica | Meta |
|---------|------|
| Casos aprobados por criterio de aceptación | 100 % |
| Fugas de datos entre distribuidoras | 0 |
| Operaciones críticas con fila de auditoría | 100 % |
| Pruebas de la suite backend en verde | 100 % |
| Defectos críticos corregidos antes del 02/12 | 100 % (hito 227) |

### Severidad de defectos (tarea 218)
| Severidad | Cuándo |
|-----------|--------|
| Crítica | Fuga de datos entre distribuidoras, bloquea un RF completo, cálculo de dinero o inventario incorrecto, o la migración impide arrancar |
| Alta | Un criterio de aceptación no se cumple pero existe un rodeo |
| Media | Error en un caso negativo o en una validación (código HTTP o mensaje distinto) sin afectar datos |
| Baja | Texto, estilo o mensaje sin efecto en datos ni en el flujo |

### Plantilla de reporte de resultados (211–214, 216)
Los casos de aceptación tienen su resultado en «Resultados de los casos de aceptación». Esta plantilla es para los casos complementarios, CP-TEN, INT y CP-REG.

| ID caso | RF | Tipo | Ejecutado por | Fecha | Resultado (Aprobado / Fallido / Bloqueado) | Evidencia (captura o video y minuto) | Defecto |
|---------|----|------|---------------|-------|--------------------------------------------|--------------------------------------|---------|
| CP-63-04 | RF63 | Funcional | | | | | |

Registro de defectos (216): caso → resultado → evidencia, con severidad, RF y módulo, mismo formato de FP-15 §4.2.

---

## Responsables y cronograma

| Tarea | Fecha | Tipo | Responsable | Qué |
|-------|-------|------|-------------|-----|
| 209 | Jue 26/11 | QA | Israel Bulla Rey | Este plan |
| 210 | Vie 27/11 (hecho el 25/11) | QA | Israel Bulla Rey | Casos de aceptación CP-44 … CP-54 en `Casos_de_Prueba_Funcionales_RF63_RF71_reducido.docx`, uno por RF de RF63–RF71 (dos en RF63 y RF70), con negativos: cupo superado y planilla vencida con BLOQUEAR (409 CREDITO_BLOQUEADO) y con SOLO_ALERTA (advertencia), cuota alcanzada (409) en usuarios, productos, comerciantes y almacenamiento, archivo de más de 5 MB (400), recurso de otra distribuidora (404), Gerente en `/plataforma` (403), plantilla sin columnas (400), SKU repetido (409), pedido bajo el monto mínimo (advertencia) |
| 201 | Vie 27/11 | REV | Zharick Nicole Hernandez Arevalo | Merge a `main` y despliegue en Render (entrada de las pruebas) |
| 211 | Vie 27/11 | QA | Zharick Nicole Hernandez | Casos de aceptación CP-44 … CP-54 sobre Render, verificados por Ayde Arevalo (CP-44 … CP-50) y el Equipo RESET (CP-51 … CP-54): 11 aprobados, con video y minuto de evidencia |
| 212 | Sáb 28/11 | QA | Daniela Garcia Peñaranda | Cruces entre módulos (INT-01 a INT-04) |
| 213 | Sáb 28/11 | QA | Juan Sebastián Guerrero Bautista | Aislamiento, cuotas y auditoría con la distribuidora B ya creada (CP-TEN-13 a 16, CP-70-04 a 13, CP-71-01 a 08, INT-06) |
| 214 | Sáb 28/11 | QA | Israel Bulla Rey | Regresión RF46–RF62 (CP-REG-05 a CP-REG-08) |
| 215 | Vie 27/11 | CLI | Zharick Nicole Hernandez Arevalo | Sesión de aceptación con la cliente Ayde Arevalo en Mágico Sabor: CP-44 … CP-50 (Acta 7) |
| 216 | Lun 30/11 | QA | Angie Nikol Ortiz Amaya | Consolidar resultados y lista de defectos (hito 226) |
| 217 | Vie 27/11 | DOC | Angie Nikol Ortiz Amaya | Acta 7 (sesión con la cliente, CP-44 … CP-50) y Acta 8 (casos del Superadministrador, CP-51 … CP-54, verificados por el Equipo RESET), aprobadas por Jesús Gabriel Torres Daza. Compromiso del Acta 7: revisar o eliminar los datos de ejemplo creados en Mágico Sabor (como el proveedor colombina) |
| 218 | Mar 01/12 | QA | Zharick Nicole Hernandez Arevalo | Causa raíz, severidad y asignación de defectos |
| 219 | Mié 02/12 | BE | Daniela Garcia Peñaranda | Corregir críticos de backend (prueba que lo reproduce + fix) |
| 220 | Mié 02/12 | FE | Emerson Amir Vera Gonzalez | Corregir críticos de frontend (hito 227) |
| 221 | Jue 03/12 mañana | QA | Angie Nikol Ortiz Amaya | Re-ejecutar los casos que fallaron |
| 222 | Jue 03/12 mañana | QA | Israel Bulla Rey | Repetir la regresión (CP-REG-09) |
| 223 | Jue 03/12 tarde | CLI | Jesús Gabriel Torres Daza | Repasar con el cliente lo corregido y firmar el acta (hito 228) |
| 224 | Jue 03/12 tarde | DOC | Angie Nikol Ortiz Amaya | FP-15 §4.3 Pruebas de Aceptación con los casos CP-44 … CP-54 y sus resultados (hito 229) |
| 225 | Jue 03/12 tarde | REV | Zharick Nicole Hernandez Arevalo | Revisar y aprobar el reporte final |

Riesgo de calendario: las pruebas sobre Render empiezan cuando termina el despliegue de 201 (Vie 27/11). Si se atrasa, 213 y 214 arrancan en local y se repiten en Render.

---

## Criterios de Aceptación Globales
- Toda entidad nueva de una distribuidora (proveedor, categoría, factor, política, esquema, plantilla, código de homologación) responde 404 desde otra distribuidora.
- `/api/plataforma/panel`, `/planes` y `/auditoria` responden 403 a todo rol distinto de SUPERADMINISTRADOR.
- Al alcanzar la cuota de usuarios, productos, comerciantes o almacenamiento la operación responde 409 CUOTA_PLAN_ALCANZADA y no guarda nada. La cuota de llamadas IA no bloquea: la voz sigue con el clasificador de respaldo (OpenNLP) y muestra el aviso de cuota agotada.
- Cada operación crítica exitosa deja su fila de auditoría con fecha_hora, IP, distribuidora y usuario.
- Los comportamientos de la Iteración 2 se mantienen como valores por defecto: Excel de Nutresa (plantilla RELLENAR_CATALOGO), liquidación con MARGEN con el mismo `total_ganancia` y tiempo de entrega global (`recomendacion.tiempo-entrega-dias`) solo como respaldo para un producto sin proveedor; con V10, Nutresa usa 1 día hábil.
- Ningún endpoint responde 500 ante períodos sin datos o configuraciones vacías.
