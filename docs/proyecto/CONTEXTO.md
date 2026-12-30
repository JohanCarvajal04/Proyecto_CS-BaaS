# Contexto común del proyecto BaaS

Estado al **29 de diciembre de 2026**. Este documento reúne lo que debe saber cada integrante, y el asistente de IA que use, antes de proponer o programar algo.

| Marca | Significado |
|---|---|
| **Decidido** | Consta en los documentos del proyecto o ya está instalado |
| **Propuesta** | Es una recomendación. No aplicarla hasta que los tres la aprueben |
| **Pendiente** | Nadie lo ha definido. Preguntar al equipo, no inventarlo |

> Este repositorio es público. No escribir contraseñas, tokens, claves, direcciones IP de la VPN, correos ni datos personales.

Los servidores, versiones, redes y puertos están en [docs/infraestructura/README.md](../infraestructura/README.md). Si un documento anterior dice otra cosa sobre la infraestructura, vale ese README.

## 1. Qué es el proyecto

**BaaS** significa aquí *Business as a Service*, **no** *Backend as a Service*. Es una plataforma web para que una empresa contrate departamentos externos (por ejemplo, marketing o finanzas). BaaS coordina a los profesionales que hacen el trabajo y la empresa recibe entregables supervisados.

- **Usuarios:** empresas clientes, profesionales, proveedores, aliados y personal administrativo de BaaS.
- **Funciones principales:** contratar servicios y planes, asignar tareas a profesionales, revisar entregables, cobrar y pagar, y atender reclamos.
- **Departamentos de servicio:** Marketing y Diseño; Administración y RR. HH.; Tecnología y Datos; Atención y Ventas; Finanzas y Legal. Los cinco usan los mismos microservicios; no son cinco aplicaciones.
- **Nombre:** el proyecto se llama BaaS. "ARIOSTO" se usa como identificador en los servidores y redes, y esos nombres técnicos no se cambian. El nombre comercial está pendiente.

## 2. Equipo y nodos

| Integrante | Nodo | Función en Swarm | Microservicios |
|---|---|---|---:|
| Scarleth | `ariosto-nodo-01` | Manager | 4 |
| Johan | `ariosto-nodo-02` | Worker | 4 |
| Bryan | `ariosto-nodo-03` | Worker | 5 |

El reparto 4/4/5 está **decidido**. Qué microservicios van en cada nodo está en **propuesta** (sección 5). También falta confirmar si cada quien programa los servicios de su propio nodo.

## 3. Los 13 microservicios

La lista está **decidida**.

| N.º | Nombre | Qué hace |
|---:|---|---|
| 1 | `ms-identidad` | Registro, acceso, roles, permisos e invitaciones |
| 2 | `ms-catalogo` | Departamentos de servicio, planes y precios por país |
| 3 | `ms-contratos` | Cotizaciones, contratos, suscripciones y renovaciones |
| 4 | `ms-talento` | Perfiles, verificación, disponibilidad, tarifas y cobertura |
| 5 | `ms-ordenes` | Solicitudes, órdenes, asignación, agenda, tareas y plazos |
| 6 | `ms-colaboracion-calidad` | Mensajes, archivos, versiones, revisión y aceptación de entregables |
| 7 | `ms-finanzas` | Facturas, cobros, comisiones, liquidaciones y devoluciones |
| 8 | `ms-experiencia-cliente` | Tickets, reclamos, encuestas y satisfacción |
| 9 | `ms-notificaciones` | Correo, SMS y avisos en el portal |
| 10 | `ms-analitica` | Paneles por rol, país y departamento, con datos anonimizados |
| 11 | `ms-configuracion` | Países, monedas, idiomas, impuestos y reglas locales |
| 12 | `ms-ecosistema` | API pública, referidos, marca blanca, formación e informes |
| 13 | `ms-auditoria` | Registro inmutable de eventos e historial |

El frontend, el API Gateway, Keycloak, PostgreSQL, Redis y Portainer no cuentan dentro de los 13.

**Pendiente en los 13:** quién lo programa, lenguaje y framework, puerto interno, memoria, y para qué usa Redis.

### Relaciones que constan en el diseño

- `ms-contratos` → `ms-finanzas`, en cancelaciones y reembolsos.
- `ms-talento` ↔ `ms-ordenes`, cuando se rechaza una asignación o falta cobertura.
- `ms-notificaciones`, `ms-analitica` y `ms-auditoria` reciben eventos de los demás.

| Publica | Eventos |
|---|---|
| `ms-identidad` | UsuarioRegistrado, RolAsignado |
| `ms-catalogo` | PrecioPublicado |
| `ms-contratos` | ContratoActivado, SuscripcionRenovada |
| `ms-talento` | ProfesionalHabilitado, OfertaAceptada |
| `ms-ordenes` | SolicitudCreada, TareaAsignada, SLAEnRiesgo |
| `ms-colaboracion-calidad` | EntregableEnviado, EntregableAprobado |
| `ms-finanzas` | PagoConfirmado, LiquidacionPagada |
| `ms-experiencia-cliente` | ReclamoAbierto, EncuestaRespondida |
| `ms-configuracion` | PaisHabilitado |
| `ms-ecosistema` | ReferidoConvertido |

Las llamadas REST exactas entre servicios están **pendientes**.

## 4. Reglas de arquitectura

**Decidido**

1. Cada microservicio es dueño de su propia base de datos lógica en PostgreSQL. Ninguno entra a la base de otro: pide el dato por API o recibe un evento.
2. La comunicación es por REST y por eventos, con un API Gateway como entrada única.
3. Redis se usa como caché. PostgreSQL guarda el dato verdadero, y si Redis falla el servicio debe seguir funcionando.
4. Los datos de cada empresa cliente están aislados, con roles y permisos.
5. Los datos personales de los profesionales se guardan separados y seudonimizados. La analítica solo recibe datos anonimizados.
6. Se despliega con Docker Swarm. No se usa `localhost` para llamar a otro servicio: se usa su nombre.
7. El diseño anterior con Kubernetes, Terraform y Helm no se aplica en este laboratorio.

**Previsto en el diseño, sin confirmar:** Keycloak para el acceso, Kafka para los eventos, tres instancias de Redis con Sentinel, y seis portales web.

## 5. Propuesta de reparto (falta aprobarla)

Los servicios que participan en un mismo proceso van juntos, porque los nodos se comunican por Internet. Entre los nodos 01 y 03 se midieron 87 ms de promedio, con picos de 299 ms.

| Nodo | Microservicios | Motivo |
|---|---|---|
| 01, Scarleth (4) | `ms-identidad`, `ms-notificaciones`, `ms-analitica`, `ms-auditoria` | Servicios transversales. Tres solo reciben eventos, así que toleran mejor la demora |
| 02, Johan (4) | `ms-catalogo`, `ms-configuracion`, `ms-contratos`, `ms-finanzas` | Proceso comercial: precio, impuestos, contrato y cobro |
| 03, Bryan (5) | `ms-ordenes`, `ms-talento`, `ms-colaboracion-calidad`, `ms-experiencia-cliente`, `ms-ecosistema` | Proceso operativo: solicitud, asignación, entrega y reclamo |

`ms-ecosistema` es el menos relacionado con su grupo. Completa los cinco del nodo 03.

Los pares contratos-finanzas y talento-ordenes salen del diseño. Los demás se agruparon por su función, no por llamadas confirmadas. Hay que revisar el reparto cuando se definan las llamadas REST y la memoria de cada servicio.

## 6. Otras propuestas técnicas (falta aprobarlas)

1. **Un PostgreSQL por nodo**, con las bases de los servicios de ese nodo. Cada servicio conserva su base propia y sus consultas no viajan por Internet. Con un solo PostgreSQL, los servicios de los otros dos nodos sumarían la demora de la red a cada consulta, y todo se detendría si ese nodo se apaga.
2. **Un Redis independiente por nodo**, sin Sentinel en la primera entrega. La caché queda cerca de quien la usa.
3. **Aplazar Kafka y Keycloak hasta medir la memoria.** Kafka reserva 1 GB de memoria Java si no se cambia su configuración [1]. Keycloak recomienda un límite de 2 GB para despliegues pequeños de producción y de al menos 750 MB como mínimo orientativo [2]. Docker detecta hoy 2 GB en el nodo 01.
4. **El mismo lenguaje y framework para los tres**, para compartir código y revisarse entre todos.
5. **Un solo repositorio compartido**, este, con ramas cortas por tarea.

## 7. Qué falta decidir

### Antes de programar

| N.º | Decisión | Quién |
|---:|---|---|
| 1 | Fecha de entrega y qué funciones son obligatorias en la primera entrega | Preguntar al docente |
| 2 | Si el docente exige que el sistema siga funcionando cuando se apaga un nodo | Preguntar al docente |
| 3 | Lenguaje y framework | Los tres |
| 4 | Aprobar o cambiar el reparto de la sección 5 | Los tres |
| 5 | Dónde van PostgreSQL y Redis | Los tres |
| 6 | Con qué se envían los eventos en la primera entrega | Los tres |

### Después

- Contratos de las API y puertos internos.
- Cuál servicio es dueño de los datos de "Empresa": `ms-identidad` o `ms-contratos`.
- Herramienta del API Gateway y tecnología del frontend.
- Ramas, revisión de cambios, registro de imágenes y automatización.
- Pagos, facturación electrónica, correo, SMS, firma y almacenamiento de archivos: proveedor y si entran en la primera entrega.
- Respaldo de las bases de datos.

### Diferencias encontradas entre documentos

| Tema | Qué pasa | Qué vale hoy |
|---|---|---|
| Infraestructura | El traspaso marca como "por definir" los nodos 02 y 03, la VPN, Docker y Portainer | Ya están instalados. Vale el README de infraestructura |
| Caída de un nodo | Se recomienda tolerancia a fallos, pero cada servicio está fijado a su nodo | Si un nodo se apaga, sus servicios se detienen. Depende de la decisión 2 |
| Managers | Un documento del 27/12 proponía tres | Hay uno, el nodo 01 |
| Repositorios | El diseño de diciembre proponía uno por servicio | Existe uno compartido. Falta ratificarlo |
| Base de Talento | El diseño habla de 22 tablas, pero el traspaso solo nombra 18 | Falta revisar el archivo `talento_schema.sql` |

## 8. Reglas para los asistentes de IA

1. Leer este documento y el README de infraestructura antes de proponer cambios.
2. No tratar una **propuesta** como decidida ni completar un dato **pendiente**: preguntar.
3. No programar microservicios hasta cerrar las decisiones de "Antes de programar".
4. No agregar, quitar ni renombrar microservicios sin acuerdo de los tres.
5. Al cerrar una decisión, actualizar aquí la sección correspondiente y la fecha.

## Fuentes

- Documento integrado V2.2 y manual de configuración inicial, según el traspaso técnico del 29/12/2026.
- Respuestas de Scarleth a las 12 preguntas del equipo, 29/12/2026.
- [1] [Script de arranque de Apache Kafka](https://github.com/apache/kafka/blob/trunk/bin/kafka-server-start.sh).
- [2] [Guía de contenedores de Keycloak](https://www.keycloak.org/server/containers).
