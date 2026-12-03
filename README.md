# TicketMAX

Plataforma para vender y validar tickets de eventos de todo tipo: entradas, consumiciones, estacionamiento y más. Boliches y organizadores publican sus eventos y TicketMAX cobra una comisión como costo de servicio.

> **Estado:** etapa de definición. Todavía no hay código.
> Marca sin verificar: ver la advertencia en [docs/LEGAL.md](docs/LEGAL.md#7-marca-y-nombre).

## Cómo funciona

1. El organizador se registra y vincula su cuenta de Mercado Pago.
2. Crea un evento y define los tipos de ticket, precios y cupos.
3. El comprador elige y paga.
4. Recibe un QR único por ticket.
5. En la puerta, barra o estacionamiento se escanea y se valida una sola vez.

## Actores

| Actor | Qué hace |
|---|---|
| Comprador | Busca eventos, compra y presenta su QR |
| Organizador | Publica eventos, ve ventas y gestiona su equipo |
| Validador | Escanea QR en puerta, barra o estacionamiento |
| Administrador TicketMAX | Aprueba organizadores, define comisiones y da soporte |

## Stack propuesto

| Capa | Tecnología |
|---|---|
| Lenguaje | TypeScript (frontend y backend) y SQL |
| Web y API | Next.js (App Router) + React |
| Estilos | Tailwind CSS |
| Base de datos | PostgreSQL + Prisma |
| Pagos | Mercado Pago (modelo marketplace, a validar) |
| Escáner | PWA en el MVP; app con Expo (React Native) más adelante |
| Tests | Vitest + Playwright |
| CI | GitHub Actions |

El porqué de cada elección está en [docs/ARQUITECTURA.md](docs/ARQUITECTURA.md).

## Documentación

| Documento | Contenido |
|---|---|
| [BACKLOG.md](BACKLOG.md) | Tareas priorizadas |
| [docs/REQUISITOS.md](docs/REQUISITOS.md) | Alcance del MVP y requisitos |
| [docs/ARQUITECTURA.md](docs/ARQUITECTURA.md) | Tecnologías, modelo de datos y seguridad |
| [docs/ROADMAP.md](docs/ROADMAP.md) | Por dónde empezar y en qué orden |
| [docs/LEGAL.md](docs/LEGAL.md) | Aspectos legales y fiscales (Argentina) |
| [docs/DECISIONES.md](docs/DECISIONES.md) | Decisiones tomadas y pendientes |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Forma de trabajo en GitHub |

## Primeros pasos

1. Responder las preguntas abiertas de [docs/DECISIONES.md](docs/DECISIONES.md).
2. Hacer la prueba técnica de pagos (Fase 0 del [roadmap](docs/ROADMAP.md)).
3. Recién después, crear el proyecto base.

## Licencia

Código privado, todos los derechos reservados. Mantener el repositorio como **privado**.
