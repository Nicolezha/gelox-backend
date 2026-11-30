# 🍦 GELOX — Backend

> Plataforma SaaS multi-distribuidora para la gestión de distribuidoras de helados: inventario, ventas por varios canales (ventanilla, rural y comerciantes), planillas y crédito de comerciantes, recomendación de compras, asistente de voz, catálogo multimarca con proveedores, reportes exportables y una landing pública por distribuidora. La distribuidora piloto es **Mágico Sabor**; el equipo RESET administra la plataforma como Superadministrador.

![Java](https://img.shields.io/badge/Java-25-007396?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.5.14-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Supabase-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Admin%20SDK%209.9-FFCA28?style=flat-square&logo=firebase&logoColor=black)

---

## 📋 Tabla de contenidos

1. [Stack tecnológico](#-stack-tecnológico)
2. [Arquitectura](#-arquitectura)
3. [Módulos del sistema](#-módulos-del-sistema)
4. [Requisitos previos](#-requisitos-previos)
5. [Variables de entorno](#-variables-de-entorno)
6. [Instalación y ejecución local](#-instalación-y-ejecución-local)
7. [Pruebas](#-pruebas)
8. [Despliegue](#-despliegue)
9. [Estructura de carpetas](#-estructura-de-carpetas)
10. [Base de datos](#-base-de-datos)
11. [Equipo de desarrollo](#-equipo-de-desarrollo)

---

## 🛠️ Stack tecnológico

| Tecnología | Versión | Uso |
|---|---|---|
| Java | 25 | Lenguaje principal |
| Spring Boot | 3.5.14 | Framework base (Web, JPA, Security, AOP, Validation, Actuator, Mail) |
| PostgreSQL en Supabase | — | Base de datos relacional en la nube |
| Flyway | — | Migraciones versionadas (V1 a V10) |
| Firebase Admin SDK | 9.9.0 | Autenticación y verificación de tokens |
| Supabase Storage | — | Imágenes (fotos, productos, logotipo y favicon de cada distribuidora) |
| Apache POI | 5.3.0 | Excel: pedidos al proveedor según su plantilla y reporte financiero |
| OpenPDF | 2.0.3 | PDF del reporte financiero |
| LLM (API tipo *chat completions*) | — | Interpretación de comandos del asistente de voz |
| Apache OpenNLP | 2.5.12 | Clasificador de intenciones de respaldo cuando el LLM no responde o se agota la cuota de IA |
| Spring Mail (SMTP, Brevo por defecto) | — | Correos de recuperación de contraseña y acceso del gerente titular |
| Lombok | — | Reducción de boilerplate |
| JUnit 5 + Mockito + H2 | — | Pruebas unitarias e integración en memoria |

---

## 🏗️ Arquitectura

Arquitectura en **tres capas** (Controlador → Servicio → Repositorio) con aislamiento de datos por distribuidora (*multi-tenant*) y aspectos transversales para roles, auditoría y cuotas.

```
Cliente (Frontend React)
        │
        │  HTTP + Authorization: Bearer <Firebase ID Token>
        ▼
┌──────────────────────────────────────────────────────────┐
│                     Spring Security                      │
│                   FirebaseAuthFilter                     │
│  · Verifica el token con Firebase Admin SDK              │
│  · Carga el usuario y su distribuidora (tenant)          │
│  · Bloquea si la distribuidora está suspendida/inactiva  │
│  · Audita ACCESO_BLOQUEADO y TOKEN_INVALIDO              │
└──────────────────┬───────────────────────────────────────┘
                   │
        ┌──────────▼──────────┐
        │    Controllers      │  @RestController  /api/**
        │  · @RequiereRol     │◄── RolVerificacionAspect (AOP)
        └──────────┬──────────┘
                   │
        ┌──────────▼──────────┐
        │      Services       │◄── @Auditable → AuditoriaAspect (log global)
        │                     │◄── CuotaService (cuotas del plan)
        └──────────┬──────────┘
                   │
        ┌──────────▼──────────┐
        │    Repositories     │◄── TenantFilterAspect / TenantEntityListener
        └──────────┬──────────┘     (cada distribuidora ve solo sus datos)
                   │
        ┌──────────▼──────────┐
        │  PostgreSQL         │  Supabase
        │  Supabase Storage   │
        └─────────────────────┘
```

### Flujo de autenticación

1. El frontend obtiene un **Firebase ID Token** al iniciar sesión con Firebase Auth.
2. Cada petición envía el token en `Authorization: Bearer <token>`.
3. `FirebaseAuthFilter` verifica el token, carga el usuario y fija su distribuidora en `TenantContext`.
4. Si la distribuidora está **suspendida** o **inactiva**, responde 403 y el frontend muestra la pantalla de distribuidora bloqueada con el contacto de soporte.

### Multi-tenant

Cada entidad de negocio pertenece a una distribuidora (`tenant_id`). `TenantEntityListener` asigna la distribuidora al guardar y `TenantFilterAspect` filtra las consultas, de modo que un recurso de otra distribuidora responde **404**. Solo los endpoints de `/api/plataforma/**` consultan datos de todas las distribuidoras, y solo para el Superadministrador.

### Control de acceso por roles

`@RequiereRol` restringe métodos por rol; `RolVerificacionAspect` responde **403** si el usuario no tiene uno de los roles requeridos.

| Rol | Alcance |
|---|---|
| `SUPERADMINISTRADOR` | Plataforma: distribuidoras, planes y cuotas, panel consolidado y log de auditoría (equipo RESET) |
| `ADMINISTRADOR` | Gerente de una distribuidora: todo lo de su distribuidora, usuarios internos, identidad, crédito, liquidación y reportes |
| `ENCARGADO_INVENTARIO` | Catálogo, inventario, proveedores, plantillas de exportación, pedidos y recomendaciones |
| `ENCARGADO_VENTAS` | Ventas, comerciantes, planillas y cierre de caja |

### Auditoría y cuotas

- **Auditoría (RF71):** las operaciones críticas anotadas con `@Auditable` y los eventos de seguridad quedan en la tabla `auditoria` con fecha y hora, IP, distribuidora, usuario, rol y detalle. Una operación que falla no deja fila. Las 26 acciones están en `gobierno/AccionAuditoria.java`.
- **Cuotas (RF70):** cada distribuidora tiene un plan de suscripción. Al alcanzar el límite de usuarios, productos, comerciantes o almacenamiento, la operación responde **409** `CUOTA_PLAN_ALCANZADA` con `cuota`, `limite` y `usado`, y no guarda nada. Al agotar las llamadas de IA del mes, la voz sigue con el clasificador de respaldo y devuelve un `aviso`.

---

## 📦 Módulos del sistema

### 🔐 Autenticación y sesión

| Método | Ruta | Descripción |
|---|---|---|
| `POST` | `/api/auth/verificar` | Verifica el token y retorna el perfil del usuario |
| `GET` | `/api/auth/perfil` | Perfil del usuario autenticado |
| `POST` | `/api/auth/cerrar-sesion` | Cierra la sesión |
| `POST` | `/api/auth/recuperar-contrasena` | Envía el enlace de recuperación al correo |

### 👥 Usuarios internos y perfil

El Gerente crea, edita, deshabilita y habilita los usuarios de su distribuidora (sujeto a la cuota de usuarios).

| Método | Ruta | Descripción |
|---|---|---|
| `GET` | `/api/usuarios` · `/api/usuarios/{id}` | Listar u obtener usuarios |
| `POST` | `/api/usuarios` | Crear usuario (JSON o multipart con foto) |
| `PUT` | `/api/usuarios/{id}` | Editar usuario |
| `DELETE` | `/api/usuarios/{id}` | Deshabilitar usuario |
| `PATCH` | `/api/usuarios/{id}/habilitar` | Habilitar usuario |
| `PUT` | `/api/perfil/{userId}` | Actualizar datos del perfil |
| `POST` | `/api/perfil/{userId}/foto` | Subir foto de perfil |
| `PUT` | `/api/perfil/{firebaseUid}/contrasena` | Cambiar contraseña |

### 📊 Dashboard gerencial

| Método | Ruta | Descripción |
|---|---|---|
| `GET` | `/api/dashboard/kpis` | KPIs del día |
| `GET` | `/api/dashboard/inversion-ingresos` | Serie inversión vs ingresos |
| `GET` | `/api/dashboard/ventas-por-canal` | Ventas por canal |
| `GET` | `/api/dashboard/top5-comerciantes` | Top 5 comerciantes |
| `GET` | `/api/dashboard/eventos` | Eventos del sistema (paginado) |

### 🗂️ Catálogo multimarca, categorías y unidades (RF64)

Productos con SKU propio, marca, proveedor, categoría propia, costos y precios, y factores de conversión entre unidades (por ejemplo CJ → UN, PAQ → UN). Crear o reactivar un producto valida la cuota de productos.

| Método | Ruta | Descripción |
|---|---|---|
| `GET` | `/api/catalogo/productos` | Catálogo de la distribuidora con filtros |
| `POST` | `/api/catalogo/productos` | Crear producto (JSON o multipart con imagen) |
| `PUT` | `/api/catalogo/productos/{id}` | Editar producto |
| `PATCH` | `/api/catalogo/productos/{id}/activar` | Reactivar producto |
| `DELETE` | `/api/catalogo/productos/{id}` | Eliminar producto (borrado lógico) |
| `GET` · `POST` | `/api/categorias` | Categorías propias de la distribuidora |
| `GET` · `POST` | `/api/unidades` | Unidades de medida (UN, CJ y BOL vienen al aprovisionar) |
| `GET` … `PATCH` | `/api/productos/**` | API anterior de productos, que sigue usando el inventario |

### 🏭 Proveedores (RF63)

Varios proveedores por distribuidora con contacto comercial, tiempo de entrega (días hábiles o calendario) y monto mínimo de pedido. El monto mínimo genera una advertencia, no bloquea.

| Método | Ruta | Descripción |
|---|---|---|
| `GET` · `POST` | `/api/proveedores` | Listar o registrar proveedores |
| `GET` · `PUT` | `/api/proveedores/{id}` | Consultar o editar un proveedor |
| `PATCH` | `/api/proveedores/{id}/activar?activo=` | Activar o desactivar |

### 📤 Plantillas de exportación de pedidos (RF67)

Cada proveedor tiene su formato: **GENERAR_FILAS** (columnas, orden y encabezados propios) o **RELLENAR_CATALOGO** (llena un Excel base, como el de Nutresa en `templates/catalogo.xlsx`), más códigos de homologación por producto.

| Método | Ruta | Descripción |
|---|---|---|
| `GET` · `PUT` | `/api/proveedores/{id}/plantilla` | Consultar o guardar la plantilla |
| `POST` | `/api/proveedores/{id}/plantilla/vista-previa` | Vista previa sin guardar |
| `PUT` | `/api/proveedores/{id}/homologaciones` | Códigos de homologación |

### 📦 Inventario y pedidos al proveedor

| Método | Ruta | Descripción |
|---|---|---|
| `GET` | `/api/inventario/productos` · `/alertas` · `/muerto` | Stock, alertas de stock bajo e inventario sin movimiento |
| `POST` · `GET` | `/api/inventario/pedidos` | Crear pedido (uno por proveedor) e historial |
| `GET` | `/api/inventario/pedidos/{id}` | Detalle con comparación pedido vs recibido |
| `GET` | `/api/inventario/pedidos/{id}/exportar` | Archivo del pedido con la plantilla del proveedor |
| `POST` | `/api/inventario/entradas` | Registrar entrada de mercancía |
| `POST` | `/api/inventario/perdidas` | Registrar pérdida |

### 🧠 Recomendación de compras (RF54–RF57)

Calcula qué pedir según la demanda, el stock, el tiempo de entrega de cada proveedor y el presupuesto; el Encargado decide cada ítem y genera un pedido por proveedor.

| Método | Ruta | Descripción |
|---|---|---|
| `POST` | `/api/recomendaciones` | Calcular una recomendación |
| `GET` | `/api/recomendaciones` · `/metricas` · `/{id}` | Historial, métricas y detalle |
| `PATCH` | `/api/recomendaciones/{id}/items/{itemId}` | Aprobar, modificar o rechazar un ítem |
| `POST` | `/api/recomendaciones/{id}/pedido` | Generar los pedidos |

### 🎙️ Asistente de voz (RF46–RF53, RF55–RF56)

Interpreta comandos en español (ventas de ventanilla y rurales, consultas de inventario e indicadores, cierre del día, pedidos y recomendaciones). Usa el LLM configurado y, si no responde o se agotó la cuota de IA, el clasificador OpenNLP. Cada comando queda en `comando_voz` con su método de clasificación.

| Método | Ruta | Descripción |
|---|---|---|
| `POST` | `/api/voz/interpretar` | Interpreta el texto y devuelve el resumen a confirmar (y `aviso` si aplica) |
| `POST` | `/api/voz/confirmar` | Confirma o cancela la operación pendiente |

### 💸 Ventas y clientes

| Método | Ruta | Descripción |
|---|---|---|
| `GET` | `/api/ventas/catalogo` | Catálogo disponible para venta |
| `POST` | `/api/ventas/calcular` · `/iniciar` · `/confirmar` | Venta por ventanilla |
| `GET` · `POST` | `/api/ventas/rural` | Pedidos rurales (cajas y unidades sueltas, costo de envío) |
| `GET` · `POST` | `/api/ventas/clientes-rurales` | Clientes rurales |
| `GET` · `PUT` | `/api/clientes` · `/api/clientes/buscar` · `/api/clientes/{id}` | Clientes |

### 🏪 Comerciantes, planillas, crédito y liquidación (RF65, RF66)

- **Crédito:** política por defecto de la distribuidora (cupo, plazo y política ante vencimiento `BLOQUEAR` o `SOLO_ALERTA`) y excepción por comerciante. Al despachar, si la deuda supera el cupo o hay planillas vencidas, responde 409 `CREDITO_BLOQUEADO` o crea la planilla con advertencias.
- **Liquidación:** esquema `MARGEN`, `COMISION` o `TARIFA_FIJA`. La planilla liquidada queda cerrada y no se recalcula si cambia el esquema.

| Método | Ruta | Descripción |
|---|---|---|
| `GET` · `POST` | `/api/comerciantes` | Listar o crear comerciantes (cuota de comerciantes) |
| `PUT` | `/api/comerciantes/{id}` | Editar comerciante |
| `PATCH` | `/api/comerciantes/{id}/estado` | Activar o desactivar |
| `GET` | `/api/comerciantes/{id}/planillas` · `/{planillaId}` | Historial y detalle de planillas |
| `POST` | `/api/planillas/despacho` | Crear el despacho del día (evalúa el crédito) |
| `PUT` | `/api/planillas/{id}/despacho` | Actualizar el despacho |
| `POST` | `/api/planillas/{id}/liquidar` | Liquidar con el esquema vigente y el efectivo recibido |
| `PATCH` | `/api/planillas/{id}/fecha-limite` | Prorrogar la fecha límite de pago |
| `GET` | `/api/planillas/{id}/imprimir` | Planilla lista para imprimir |
| `GET` · `PUT` | `/api/credito/politica` | Política de crédito por defecto |
| `GET` · `PUT` · `DELETE` | `/api/comerciantes/{id}/credito` | Crédito del comerciante y su excepción |
| `POST` | `/api/comerciantes/{id}/abonos` | Registrar un abono (se aplica a la planilla más antigua) |
| `GET` · `PUT` | `/api/liquidacion/esquema` | Esquema de liquidación |

### 📈 Reportes

| Método | Ruta | Descripción |
|---|---|---|
| `GET` | `/api/reportes/financiero` · `/financieros` · `/grafica-inversion-ingresos` · `/por-canal` | Reporte financiero por período |
| `GET` | `/api/reportes/financiero/excel` · `/pdf` | Exportar en Excel o PDF con la identidad de la distribuidora y las secciones elegidas (RF68) |
| `GET` | `/api/reportes/diario` · `/diario/transacciones` | Consolidado y transacciones del día |
| `POST` | `/api/reportes/diario/cierre-operativo` | Cierre operativo |
| `POST` · `GET` | `/api/cierre-caja` · `/api/cierre-caja/{id}` | Cierre de caja e historial |

### 🎨 Identidad visual y landing pública (RF60, RF61)

| Método | Ruta | Descripción |
|---|---|---|
| `GET` · `PUT` | `/api/distribuidora/identidad` | Logotipo, favicon, nombre comercial y colores |
| `GET` | `/api/landing/{subdominio}/productos` · `/whatsapp` · `/info-negocio` · `/identidad` | Landing pública de cada distribuidora (sin autenticación) |
| `GET` | `/api/landing/**` (sin subdominio) | Rutas anteriores de la landing de Mágico Sabor |
| `POST` | `/api/upload` | Subida genérica de archivos |

### 🛰️ Plataforma y gobierno — Superadministrador (RF58, RF59, RF69–RF71)

| Método | Ruta | Descripción |
|---|---|---|
| `POST` · `GET` | `/api/plataforma/distribuidoras` | Aprovisionar o listar distribuidoras |
| `GET` | `/api/plataforma/distribuidoras/{id}` | Detalle con uso de cuotas |
| `PATCH` | `/api/plataforma/distribuidoras/{id}/estado` | Cambiar estado (`PRUEBA`, `ACTIVO`, `SUSPENDIDO`, `INACTIVO`) |
| `PATCH` | `/api/plataforma/distribuidoras/{id}/plan` | Asignar plan con motivo |
| `POST` | `/api/plataforma/distribuidoras/{id}/reenviar-acceso` | Reenviar el acceso al gerente titular |
| `GET` · `POST` · `PUT` · `DELETE` | `/api/plataforma/planes` · `/{id}` | Planes de suscripción y cuotas |
| `GET` | `/api/plataforma/panel?desde&hasta` | Indicadores consolidados por distribuidora |
| `GET` | `/api/plataforma/auditoria` · `/acciones` · `/usuarios` | Log de auditoría con filtros |

---

## ✅ Requisitos previos

- **JDK 25** y **Maven 3.9+** (o el wrapper `./mvnw` incluido)
- Proyecto en **[Supabase](https://supabase.com)** con PostgreSQL y un bucket de Storage
- Proyecto en **Firebase** con credenciales de Admin SDK
- Cuenta SMTP para correos (Brevo por defecto)
- Acceso a una API de LLM tipo *chat completions* para el asistente de voz (opcional: sin ella se usa el clasificador OpenNLP)

---

## 🔑 Variables de entorno

Define estas variables en tu entorno o en `src/main/resources/application-local.properties` (no lo subas al repositorio):

```properties
# Base de datos (Supabase PostgreSQL)
SUPABASE_DB_URL=jdbc:postgresql://<host>:<port>/<database>
SUPABASE_DB_USERNAME=postgres
SUPABASE_DB_PASSWORD=tu_password_supabase

# Firebase Auth
FIREBASE_SERVICE_ACCOUNT_PATH=classpath:serviceAccountKey.json
# Alternativa (Render): JSON completo de la cuenta de servicio
FIREBASE_SERVICE_ACCOUNT_JSON={"type":"service_account",...}
FIREBASE_WEB_API_KEY=tu_web_api_key_de_firebase

# Supabase Storage
SUPABASE_URL=https://<proyecto>.supabase.co
SUPABASE_SERVICE_KEY=tu_service_role_key
SUPABASE_BUCKET=fotos

# Correos (SMTP; MAIL_HOST y MAIL_PORT son opcionales, Brevo por defecto)
MAIL_HOST=smtp-relay.brevo.com
MAIL_PORT=2525
MAIL_USERNAME=tu_login_smtp
MAIL_PASSWORD=tu_clave_smtp
MAIL_FROM=remitente_verificado@dominio.com
MAIL_FROM_NAME=GELOX

# Asistente de voz — LLM (endpoint completo tipo chat completions)
LLM_API_URL=https://<proveedor>/v1/chat/completions
LLM_API_KEY=tu_api_key
LLM_MODELO=nombre_del_modelo

# Soporte que ve una distribuidora suspendida o inactiva
PLATAFORMA_SOPORTE_CORREO=soporte@dominio.com
PLATAFORMA_SOPORTE_WHATSAPP=57300...

# Servidor
PORT=8080
```

Otros valores de negocio están en `application.properties`: límite de 5 MB por archivo (`spring.servlet.multipart.max-file-size`), tiempo de entrega de respaldo de la recomendación (`recomendacion.tiempo-entrega-dias`) y tiempo máximo de espera del LLM (`llm.timeout-ms`).

---

## 🚀 Instalación y ejecución local

```bash
git clone https://github.com/Nicolezha/gelox-backend.git
cd gelox-backend
```

1. Descarga `serviceAccountKey.json` desde Firebase Console → Configuración del proyecto → Cuentas de servicio, y colócalo en `src/main/resources/` (hay un `serviceAccountKey.json.example` de referencia). **No lo subas al repositorio.**
2. Configura las variables de entorno de la sección anterior.
3. Ejecuta:

```bash
./mvnw spring-boot:run -Dspring-boot.run.profiles=local
```

La API queda en `http://localhost:8080`. Al arrancar, Flyway aplica las migraciones pendientes.

---

## 🧪 Pruebas

```bash
./mvnw test
```

En Windows, desde Git Bash: `sh ./mvnw test`. Las pruebas usan H2 en memoria y están agrupadas por requerimiento (`src/test/java/com/gelox/backend/rf01` … `rf71`), más `tenant/` (aislamiento entre distribuidoras) y `voz/`.

Colecciones Postman en la raíz del repositorio:

| Colección | Alcance |
|---|---|
| `GELOX_RF05_RF06` · `GELOX_RF47_RF48` | Iteraciones iniciales |
| `GELOX_RF46_RF53` | Asistente de voz |
| `GELOX_RF55_RF57` · `GELOX_IT2` | Recomendación, aprovisionamiento, identidad y usuarios (Iteración 2) |
| `GELOX_IT3` | Catálogo, proveedores, crédito, exportación y gobierno de la plataforma (Iteración 3) |

Los planes de prueba de cada iteración están en `QA_Plan_*.md`.

---

## ☁️ Despliegue

El backend se despliega en **Render** como Web Service con Docker (`Dockerfile` de dos etapas: compila con `eclipse-temurin:25-jdk` y ejecuta con `eclipse-temurin:25-jre`). Render despliega automáticamente la rama principal; las variables de entorno se configuran en el panel del servicio.

- Backend: `https://gelox-backend.onrender.com`
- Frontend: `https://gelox-frontend.onrender.com`

---

## 🗂️ Estructura de carpetas

```
src/main/java/com/gelox/backend/
├── auth/            # FirebaseAuthFilter, SecurityConfig
├── catalogo/        # Catálogo multimarca, categorías y unidades (RF64)
├── config/          # Firebase y propiedades del negocio
├── controllers/     # Endpoints de autenticación, usuarios, ventas, inventario, planillas, reportes, voz…
├── credito/         # Política de crédito, abonos y esquemas de liquidación (RF65, RF66)
├── dto/             # Objetos de transferencia
├── entities/        # Entidades JPA y enumerados
├── exceptions/      # Excepciones y GlobalExceptionHandler
├── exportacion/     # Plantillas de pedido por proveedor y reportes Excel/PDF (RF67, RF68)
├── gobierno/        # Planes, cuotas, panel de la plataforma y auditoría (RF69–RF71)
├── plataforma/      # Aprovisionamiento, estados e identidad de distribuidoras (RF58–RF60)
├── proveedores/     # Proveedores por distribuidora (RF63)
├── recomendacion/   # Motor y decisiones de la recomendación de compras (RF54–RF57)
├── repositories/    # Spring Data JPA
├── security/        # @RequiereRol y RolVerificacionAspect
├── services/        # Lógica de negocio general (ventas, inventario, planillas, correo, storage…)
├── tenant/          # Aislamiento multi-tenant (TenantContext, filtros y listener)
├── ventas/rural/    # Ventas rurales y clientes rurales
└── voz/             # Asistente de voz: clasificador, LLM, OpenNLP (pln/) y handlers por intención

src/main/resources/
├── application.properties
├── db/migration/    # Migraciones Flyway V1 … V10
├── pln/ · prompts/  # Modelos de OpenNLP y prompts del LLM
└── templates/       # catalogo.xlsx (plantilla base de Nutresa)
```

---

## 🗄️ Base de datos

- **Motor:** PostgreSQL en Supabase.
- **Migraciones:** Flyway en `src/main/resources/db/migration/`; `spring.jpa.hibernate.ddl-auto=none`.

| Migración | Contenido |
|---|---|
| V1 | Campos de identidad del comerciante |
| V2 · V3 | Comandos de voz y su clasificación |
| V4 | Triggers de inventario y auditoría de movimientos |
| V5 · V7 | Multi-tenant: tabla `distribuidora` y `tenant_id` en las entidades |
| V6 | Recomendación de compras |
| V8 | Precio unitario por unidad en pedidos al proveedor |
| V9 | Auditoría global, planes de suscripción, cuotas y archivos almacenados |
| V10 | Catálogo multimarca, proveedores, crédito, liquidación y plantillas de exportación |

### Tablas principales

| Área | Tablas |
|---|---|
| Plataforma | `distribuidora`, `plan_suscripcion`, `auditoria`, `archivo_almacenado` |
| Usuarios | `usuario` |
| Catálogo | `producto`, `categoria`, `unidad_medida`, `factor_conversion`, `proveedor` |
| Inventario y compras | `movimiento_inventario`, `perdida`, `pedido_proveedor`, `item_pedido_proveedor`, `plantilla_exportacion`, `plantilla_columna`, `codigo_homologacion` |
| Recomendación | `recomendacion_compra`, `item_recomendacion` |
| Ventas | `venta`, `item_venta`, `pedido_rural`, `cliente_rural`, `cierre_caja` |
| Comerciantes | `comerciante`, `planilla_comerciante`, `item_planilla`, `politica_credito`, `abono_comerciante`, `esquema_liquidacion` |
| Voz y eventos | `comando_voz`, `evento_sistema` |

### Enumerados principales

| Enumerado | Valores |
|---|---|
| `RolUsuario` | `SUPERADMINISTRADOR` · `ADMINISTRADOR` · `ENCARGADO_INVENTARIO` · `ENCARGADO_VENTAS` |
| `EstadoDistribuidora` | `PRUEBA` · `ACTIVO` · `SUSPENDIDO` · `INACTIVO` |
| `CanalVenta` | `VENTANILLA` · `RURAL` |
| `PoliticaVencimiento` | `BLOQUEAR` · `SOLO_ALERTA` |
| `TipoEsquemaLiquidacion` | `MARGEN` · `COMISION` · `TARIFA_FIJA` |
| `ModoPlantilla` | `GENERAR_FILAS` · `RELLENAR_CATALOGO` |
| `MetodoClasificacion` | `LLM` · `MODELO` (OpenNLP) · `REGLAS` |
| `MetodoPago` | `EFECTIVO` · `TRANSFERENCIA` |

---

## 👨‍💻 Equipo de desarrollo

| Nombre | Rol |
|--------|-----|
| Jesus Gabriel Torres Daza | Gerente del Proyecto, Líder de QA, Desarrollador Full Stack, Analista de Sistemas |
| Zharick Nicole Hernandez Arevalo | Líder Tecnológico, Coordinador Backend, Desarrollador Full Stack, Arquitecto de Software |
| Emerson Amir Vera Gonzalez | Coordinador Frontend, Desarrollador Full Stack, Diseñador UX/UI |
| Jose Luis Jimenez Bayona | Desarrollador Full Stack, Diseñador de Bases de Datos (DBA) |
| Daniela Garcia Peñaranda | Desarrollador Frontend, Diseñador de Bases de Datos (DBA) |
| Angie Nikol Ortiz Amaya | Desarrollador Frontend, Tester |
| Alejandro Ovallos Torrado | Desarrollador Backend, Tester |
| Israel Bulla Rey | Desarrollador Frontend, Tester |
