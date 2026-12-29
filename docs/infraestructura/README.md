# Infraestructura del Proyecto Web ARIOSTO

Estado al **29 de diciembre de 2026**. Este documento describe el entorno común del equipo para que todos partamos de lo mismo.

- **Verificado:** se comprobó en el entorno.
- **Acordado:** está en el manual del equipo, pero todavía no se aplica.
- **Pendiente:** falta definirlo o confirmarlo.

> Este repositorio es público. No escribir aquí contraseñas, tokens, claves, direcciones IP de la VPN ni enlaces de invitación. Las IP de los nodos se comparten por el chat privado del equipo.

## Resumen

Tenemos un clúster de **Docker Swarm con tres nodos**. Cada nodo es una máquina virtual con Ubuntu Server en la computadora de un integrante. Como estamos en casas distintas, los nodos se comunican por una VPN privada (Tailscale).

```text
 Nodo 01 - Scarleth        Nodo 02 - Johan         Nodo 03 - Bryan
 ariosto-nodo-01           ariosto-nodo-02         ariosto-nodo-03
 Manager (y ejecución)     Worker                  Worker
 4 microservicios          4 microservicios        5 microservicios
        |                         |                       |
        +-------- VPN privada (Tailscale) + Swarm --------+
```

La infraestructura base está lista. **Todavía no hay microservicios, bases de datos ni Redis desplegados.**

## 1. Qué infraestructura tenemos

### Herramientas y versiones

| Componente | Versión | Dónde | Estado |
|---|---|---|---|
| Ubuntu Server | 24.04.5 LTS (x86_64) | Nodo 01 | Verificado |
| Ubuntu Server | 24.04 LTS | Nodos 02 y 03 | Acordado; versión puntual por confirmar |
| Docker Engine | 29.10.2, con la versión bloqueada | Los tres nodos | Verificado |
| Docker Compose | v5.8.1 | Nodo 01 | Verificado; nodos 02 y 03 por confirmar |
| Docker Swarm | Incluido en Docker Engine | 1 Manager y 2 Workers | Verificado |
| Tailscale | 1.106.6 | Los tres nodos | Verificado |
| Portainer CE | 2.45.6 LTS | Panel en el nodo 01, un agente por nodo | Verificado |

### Servicios en ejecución

| Servicio | Réplicas | Para qué sirve |
|---|---|---|
| `portainer_portainer` | 1/1 | Panel web para ver y administrar el clúster |
| `portainer_agent` | 3/3 | Agente que conecta cada nodo con el panel |

### Bases de datos

Ninguna instalada. PostgreSQL y Redis están previstos en el manual, pero su versión, ubicación, persistencia y respaldo están **pendientes**.

### Redes

| Red | Rango | Uso |
|---|---|---|
| VPN de Tailscale | Asignado por Tailscale | Comunicación entre los tres nodos |
| Redes overlay de Swarm | `10.210.0.0/16` | Contenedores en nodos distintos |
| `ingress` | `10.210.0.0/24` | Red interna de Swarm para puertos publicados |
| Redes locales de Docker, solo en el nodo 01 | `10.201.0.0/24` y `10.202.0.0/16` | Evitan un choque con la red de Hyper-V |

**Regla obligatoria:** toda red overlay de ARIOSTO debe usar **MTU 1200**. La VPN admite paquetes más pequeños de lo habitual y, sin este ajuste, los envíos grandes pueden fallar aunque los pequeños funcionen.

```yaml
networks:
  ariosto:
    driver: overlay
    driver_opts:
      com.docker.network.driver.mtu: "1200"
```

## 2. Cómo están distribuidos los recursos

### Por nodo

| Dato | Nodo 01 | Nodo 02 | Nodo 03 |
|---|---|---|---|
| Responsable | Scarleth | Johan | Bryan |
| Nombre del servidor | `ariosto-nodo-01` | `ariosto-nodo-02` | `ariosto-nodo-03` |
| Rol en Swarm | Manager (Leader) | Worker | Worker |
| Etiqueta de ubicación | `ariosto.nodo=01` | `ariosto.nodo=02` | `ariosto.nodo=03` |
| Virtualizador | Hyper-V | Pendiente de confirmar | Pendiente de confirmar |
| vCPU | 2 | Pendiente de confirmar | 2 |
| Memoria | Dinámica, de 2 a 4 GB; Docker detecta 2 GB | Pendiente de confirmar | 4.1 GB |
| Disco | 60 GB virtuales, unos 56 GB para el sistema | Pendiente de confirmar | Pendiente de confirmar |
| Qué corre hoy | Panel y agente de Portainer | Agente de Portainer | Agente de Portainer |
| Microservicios previstos | 4 | 4 | 5 |

El valor acordado para cada máquina virtual es de 2 vCPU, 4 GB de RAM y 60 GB de disco dinámico.

El reparto 4/4/5 es una regla del equipo: Swarm no lo aplica solo. Cada servicio debe indicar su nodo:

```yaml
deploy:
  replicas: 1
  placement:
    constraints:
      - node.labels.ariosto.nodo == 01
```

Con esta regla, si un nodo se apaga, sus servicios **no** se mueven a otro.

### Puertos

| Puerto | Uso | Alcance |
|---|---|---|
| 22/TCP | SSH | Administración de cada nodo |
| 2377/TCP | Administración de Swarm | Entre nodos, hacia el Manager |
| 7946/TCP y UDP | Comunicación entre nodos | Entre nodos |
| 4789/UDP | Redes overlay | Entre nodos |
| 9443/TCP | Panel de Portainer (HTTPS) | Solo publicado en el nodo 01 |
| 9001/TCP | Agentes de Portainer | Red interna de Portainer, no publicado |

No se abrió ningún puerto en los routers como parte de esta configuración. No se debe exponer el puerto 2375/TCP. Los puertos de los microservicios están **pendientes**.

## 3. Entornos

| Entorno | Estado |
|---|---|
| Desarrollo | Pendiente: definir cómo ejecuta cada integrante su código en su computadora |
| Pruebas / integración | El clúster actual de tres nodos. Es el único entorno que existe |
| Producción | No existe. Pendiente decidir si el proyecto lo necesita |

## 4. Cómo se trabaja

### Accesos

- **VPN:** cada integrante entra a la red de Tailscale con su propia cuenta. La administra Scarleth.
- **Servidores:** cada integrante administra su máquina con su propio usuario.
- **Swarm:** los comandos `docker node`, `docker service` y `docker stack` se ejecutan solo en el nodo 01.
- **Portainer:** una cuenta por persona. Scarleth es administradora de la plataforma; Johan y Bryan tienen cuentas normales. La cuenta de administración no se comparte.

### Reglas del entorno

1. No ejecutar `docker swarm init` ni `docker swarm leave` en los nodos.
2. No actualizar Docker por separado. El cambio de versión se acuerda y se hace en los tres nodos.
3. No ejecutar `do-release-upgrade`: el equipo se mantiene en Ubuntu 24.04.
4. Avisar antes de apagar un nodo, sobre todo el 01, y apagarlo con `sudo poweroff`.
5. Mientras se trabaja en conjunto, mantener la computadora con cargador y sin suspensión automática.
6. No cambiar ni borrar `ingress` ni `portainer_agent_network`.

### Ramas y despliegues

| Tema | Estado |
|---|---|
| Repositorio | Este repositorio, con una sola rama: `main` |
| Estrategia de ramas y revisión de cambios | Pendiente |
| Registro de imágenes | Pendiente. El manual sugiere uno privado, por ejemplo GHCR |
| Forma de despliegue | Acordado: `docker stack deploy` desde el nodo 01 o Portainer |
| Automatización (CI/CD) | Pendiente |

Las imágenes deben publicarse en un registro con etiqueta de versión. Una imagen construida en una sola computadora no está disponible para los otros nodos.

## 5. Estado del proyecto

### Listo

- [x] Tres máquinas virtuales con Ubuntu Server, conectadas por la VPN.
- [x] Docker 29.10.2 en los tres nodos.
- [x] Clúster Swarm con los tres nodos en `Ready` y `Active`.
- [x] Comunicación entre contenedores: cada nodo recibió 1 MB completo desde los tres (9 combinaciones).
- [x] El nodo 01 se reincorpora al clúster después de reiniciarse.
- [x] Portainer instalado, con una cuenta por integrante.

### En proceso

- [ ] Definir los 13 microservicios: nombre, responsable, dependencias, puertos y base de datos.
- [ ] Confirmar los datos marcados como pendientes en los nodos 02 y 03.
- [ ] Ajustar la memoria del nodo 01 según lo que necesiten sus servicios.

### Falta

- [ ] PostgreSQL y Redis: versión, ubicación, persistencia y respaldo.
- [ ] Manejo de secretos y variables de configuración.
- [ ] Registro de imágenes, estrategia de ramas y proceso de despliegue.
- [ ] Red overlay y archivo de stack de la aplicación.
- [ ] Límites de CPU y memoria por servicio.

### Limitaciones conocidas

- **Un solo Manager.** Si el nodo 01 está apagado, no se puede administrar el clúster ni abrir Portainer.
- **La red depende del Internet de cada casa.** Entre los nodos 01 y 03 se midió un promedio de 87 ms, con variación entre 21 y 299 ms (20 mensajes, sin pérdida). Los servicios necesitan tiempos de espera y reintentos, y conviene ubicar en el mismo nodo los que más se llamen entre sí.
- **El nodo 03 se desconectó una vez** el 29/12/2026 y volvió al clúster sin tener que unirlo de nuevo. La causa está pendiente de confirmar.

## Mantenimiento de este documento

Actualizarlo cuando cambie una versión, un nodo, un puerto o un servicio, e indicar la nueva fecha al inicio.
