# Ferretería SaaS

**Sistema web multi-tenant para ferreterías argentinas**: venta en mostrador, stock, actualización de precios desde las listas de los proveedores y factura electrónica con ARCA (ex AFIP).

[**Probar la demo →**](https://frontend-production-c14f.up.railway.app/login)

> El código es privado: es un producto que planeo comercializar. Este repositorio explica qué hace, cómo está construido y qué problemas resolví. Si querés ver el código, lo recorro con vos en una entrevista.

---

## Probalo

Entrá a **https://frontend-production-c14f.up.railway.app/login** con:

| Rol | Email | Contraseña |
|---|---|---|
| Dueño | `Demo@prueba.test` | `demo1234` |

Es una cuenta de demo con datos inventados (60 artículos, 4 clientes, ventas de ejemplo y la caja abierta), compartida con otras personas que prueben al mismo tiempo. La facturación con ARCA está apagada: las ventas se cobran sin factura. No cargues datos reales.

**Qué conviene mirar**
- La **importación de una lista de precios** (Artículos → Importar): es el corazón del sistema.
- **Vender y facturar** con el teclado, como en un mostrador real.
- **Caja**, **cuenta corriente** de clientes y **reportes**.

---

## Capturas

**Mostrador: venta en curso, con cliente y ticket**
![Mostrador con una venta en curso](docs/img/04-mostrador-venta.png)

**Importar una lista de precios: vista previa antes de aplicar**
![Vista previa de la importación de una lista de precios](docs/img/03-importar-lista-precios.png)

| Artículos | Caja |
|---|---|
| ![Listado de artículos](docs/img/02-articulos.png) | ![Caja abierta con movimientos](docs/img/05-caja.png) |

| Clientes y cuenta corriente | Ventas |
|---|---|
| ![Clientes con saldo y límite](docs/img/06-clientes-cuenta-corriente.png) | ![Listado de ventas](docs/img/08-ventas.png) |

| Reportes | Mostrador en el celular |
|---|---|
| ![Reporte resumen de ventas](docs/img/07-reportes.png) | ![Mostrador en pantalla de celular](docs/img/09-mostrador-movil.png) |

---

## Qué problema resuelve

Una ferretería maneja miles de artículos, y los proveedores mandan sus precios en planillas o PDFs de cientos de páginas. Actualizar todo a mano es inviable, y facturar con ARCA suele ser una pelea con certificados y errores crípticos.

El sistema apunta a tres cosas, que fijé como criterios de éxito antes de escribir código:
- Una venta con factura en **menos de 15 segundos** desde el primer escaneo.
- Importar y aplicar una lista de **5.000 artículos en menos de 2 minutos**.
- Que una ferretería real lo use todos los días durante un mes.

La especificación nació de entrevistas con ferreteros: de ahí salió una hoja de preguntas que decide qué entra al MVP y qué no.

## Qué hace

Definí 17 casos de uso, repartidos entre dos roles:

**Dueño**
- Configurar la ferretería: datos fiscales, punto de venta y certificado de ARCA.
- Gestionar usuarios y artículos: cadena costo → margen → IVA, redondeos, historial de precios y ofertas.
- **Importar listas de precios** de proveedores (Excel, CSV o PDF) con vista previa antes de aplicar.
- Actualizar precios de forma masiva.
- Anular ventas con nota de crédito, controlar stock, registrar compras y consultar y reimprimir ventas.
- Cobranza de cuentas corrientes, reportes de ventas y menú personalizable.

**Vendedor**
- Buscar artículos por código de barras (escáner o cámara) o con el teclado.
- Vender y facturar con pagos mezclados, cuenta corriente, presupuestos y remitos. La factura sale imprimible con QR.
- Abrir y cerrar caja.

**Super admin de la plataforma**
- Alta y administración de ferreterías, con segundo factor (TOTP) para entrar.

---

## Cómo está hecho

```mermaid
flowchart LR
  U[Navegador<br/>Angular] --> C[Caddy<br/>proxy /api]
  C --> B[Backend<br/>Spring Boot]
  B --> DB[(MySQL 8.4<br/>Flyway)]
  B -->|solo el módulo facturación| W[ARCA<br/>WSAA + WSFEv1]
  B -.-> S[Simulador de ARCA<br/>interno]
```

| Capa | Tecnología |
|---|---|
| Frontend | Angular, TypeScript, RxJS |
| Backend | Java 17, Spring Boot, JPA/Hibernate, Maven, JWT |
| Base de datos | MySQL 8.4 con migraciones Flyway |
| Calidad | JUnit 5, Mockito, Testcontainers, ArchUnit, Karma |
| Deploy | Railway (3 servicios), Docker, Caddy |

Es un **monolito modular**: un módulo por área del negocio (catálogo, ventas, stock, clientes, compras, facturación, etc.) con límites verificados por tests de arquitectura.

**Números del proyecto**
- ~1.070 commits desde octubre de 2026.
- 49 migraciones de base de datos, 37 controladores.
- ~510 clases de test en el backend y ~200 specs en el frontend.
- 28 documentos de especificación y más de 100 documentos de trabajo por funcionalidad.

---

## Decisiones técnicas y problemas que resolví

### 1. Leer listas de precios en PDF
Los proveedores mandan PDFs de más de 150 páginas, sin estructura. Reconstruyo la tabla a partir de la posición de las palabras: infiero las columnas por los espacios verticales compartidos, ignoro los encabezados repetidos en cada página y exijo una columna de moneda cuando hay importes en dólares, en vez de adivinar. Los PDFs escaneados o con contraseña se rechazan con un mensaje claro. Lo validé con listas reales de 4.139 y 1.167 artículos.

### 2. Archivos hostiles: el parser no puede tumbar el servidor
Un archivo subido es input no confiable. El PDF se lee en una **JVM hija aparte** con memoria, tiempo y cantidad de palabras acotados, con prioridad baja de CPU y de a un archivo por vez, para que un PDF malicioso no deje sin servicio al resto de las ferreterías. Las planillas Excel se leen por eventos y con topes de columnas y celdas, a partir de una revisión de seguridad.

### 3. Facturación electrónica sin reenviar a ciegas
La integración con ARCA (WSAA para el token, WSFEv1 para el CAE) arma el XML a mano y firma con CMS. Lo difícil es la corrección:
- Cada intento se guarda **antes** de llamar a ARCA. Si hay un timeout o un error 5xx, la factura queda "en verificación" y se resuelve consultando el último comprobante autorizado, nunca reenviando a ciegas.
- Los números se asignan por serie (ferretería, ambiente, punto de venta, tipo) con turnos en base de datos.
- Hay un corte de circuito por ferretería y reintentos con espera creciente.
- El IVA se calcula por alícuota de la factura completa, porque sumar renglón por renglón rompe la tolerancia que valida ARCA.

### 4. Un simulador de ARCA propio
Para desarrollar y demostrar sin certificados reales, escribí un **simulador de ARCA** que replica las validaciones del manual del servicio, valida el XML contra los esquemas oficiales y verifica la firma. Usa el mismo cliente que el real, solo cambia el transporte. Lo simulado nunca se hace pasar por fiscal: sale con letra X y la leyenda "documento no válido como factura", y es imposible que llegue al ARCA real.

### 5. Aislamiento entre ferreterías en tres capas
- **Código**: reglas de ArchUnit que prohíben consultas sin filtrar por ferretería.
- **Repositorios**: acceso siempre acotado al tenant que sale del token.
- **Base de datos**: todas las claves foráneas de negocio son compuestas con el id de la ferretería, y un test falla si una migración agrega una clave simple.

Un test de integración con dos ferreterías confirma que leer datos de la otra devuelve 404.

### 6. Secretos y certificados
Las claves privadas de los certificados se guardan cifradas (AES-256-GCM), ligadas a su ferretería y propósito, con rotación de clave maestra sin recifrar todo. El super admin entra con segundo factor. El login tiene límite de intentos.

### 7. Probar la imagen de producción, no solo el código
Un perfil de tests construye el Dockerfile real, lo levanta contra una base vacía en modo producción y verifica salud, zona horaria, alta del super admin, lectura de PDF desde el jar, generación de un pedido de certificado, conexión contra el simulador y un **apagado ordenado**. El drenaje de 70 segundos de cada deploy está cubierto por un test que falla si alguna espera cambia.

### 8. Cuenta corriente como libro contable
Los movimientos son inmutables, con saldo cacheado protegido por restricciones de la base de datos, imputaciones explícitas y orden fijo de bloqueos entre venta, cobranza y anulación para evitar deadlocks. Cada comprobante guarda una copia de los precios al momento de la venta, así que una factura vieja nunca cambia.

---

## Estado

Versión MVP en desarrollo, con demo online. Lo diseñé y desarrollé de punta a punta: relevamiento y especificación, backend, frontend, integración con ARCA, base de datos, tests y deploy.

Trabajo con asistentes de código bajo reglas estrictas: especificación antes de código, tests como puerta de entrada y revisión de seguridad. El criterio, la arquitectura y la revisión son míos.

## Contacto

**Luca Mariño** · [GitHub](https://github.com/luca884)

---

© Luca Mariño. Todos los derechos reservados: este repositorio es solo una vitrina y no incluye código fuente.
