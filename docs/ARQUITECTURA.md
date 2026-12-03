# Arquitectura propuesta

## Enfoque

Un **monolito modular**: una sola aplicación, con módulos bien separados. Nada de microservicios al inicio.

Un solo lenguaje, **TypeScript**, en todo el proyecto: menos cambio de contexto, tipos compartidos y se puede pasar a React Native sin aprender otro lenguaje.

## Tecnologías

| Necesidad | Elección | Motivo | Alternativa |
|---|---|---|---|
| Web y API | Next.js | Sitio público indexable, panel y API en un proyecto | NestJS + React si la API crece mucho |
| Base de datos | PostgreSQL | Transacciones fuertes: clave para cupos y dinero | MySQL |
| Acceso a datos | Prisma | Tipado y migraciones | Drizzle |
| UI | Tailwind + shadcn/ui | Rápido y consistente | MUI |
| Validación de datos | Zod | Mismo esquema en cliente y servidor | Valibot |
| Autenticación | Better Auth | Autoalojada, en TypeScript | Auth.js, Clerk |
| Emails | Resend | Simple de integrar | Amazon SES |
| Hosting | Vercel + Postgres administrado (Neon o Supabase) | Poco mantenimiento | Railway, Render, AWS |
| Errores | Sentry | Enterarse antes que el organizador | |
| Paquetes | pnpm | Rápido, apto para monorepo | npm |
| Entorno | Node.js LTS | Hoy la línea 26; confirmar que el hosting la soporte | Node 24 |

Fijar las versiones exactas al crear el proyecto. Redis y colas se agregan solo si las pruebas de carga lo piden.

## Estructura inicial sugerida

```
ticketmax/
├── src/
│   ├── app/            # páginas y rutas de API
│   ├── modules/        # eventos, ordenes, pagos, tickets, validacion, usuarios
│   └── lib/            # db, auth, email, config
├── prisma/             # esquema y migraciones
├── tests/
├── docs/
└── .github/workflows/
```

La lógica de negocio vive en `modules/`, no en las páginas. Así una futura app móvil usa las mismas reglas por API.

## Modelo de datos inicial

| Entidad | Campos principales |
|---|---|
| Usuario | email, nombre |
| Organizacion | razón social, CUIT, estado, credenciales de Mercado Pago (cifradas) |
| Miembro | usuario, organización, rol |
| Evento | organización, título, fecha, lugar, edad mínima, estado |
| TipoTicket | evento, clase (entrada, consumición, estacionamiento), precio, cupo, vendidos, reservados |
| Orden | comprador, total, cargo por servicio, estado, vencimiento de reserva |
| Pago | orden, id externo, estado, monto |
| Ticket | orden, tipo, código, estado (válido, usado, anulado) |
| Validacion | ticket, validador, fecha, resultado |

El dinero se guarda en **enteros (centavos)**, nunca en decimales de punto flotante.

## Flujo de compra

1. Se crea la orden y se reserva cupo en una transacción atómica.
2. Se crea el pago en Mercado Pago con la comisión (`marketplace_fee`).
3. Mercado Pago notifica por webhook.
4. El servidor verifica la firma, consulta el pago y confirma que el monto coincida.
5. Se emiten los tickets y se envía el email.
6. Las reservas vencidas se liberan automáticamente.

El webhook debe ser **idempotente**: recibirlo dos veces no puede emitir tickets dos veces. Definir qué pasa si un pago se aprueba después de vencida la reserva.

## Pagos: riesgo principal

La documentación de [Split de Pagos 1:1](https://www.mercadopago.com.ar/developers/es/docs/split-payments/split-1-1/integration-configuration/integrate-marketplace) indica:

- Cada organizador autoriza la plataforma por OAuth.
- La comisión de Mercado Pago se descuenta primero y la de la plataforma sale del saldo restante.
- Las devoluciones se descuentan de ambas partes en proporción. Si el organizador no tiene saldo, la plataforma no puede hacer el reembolso total.
- La página dice que la solución solo admite pagos con dinero en cuenta entre cuentas de Mercado Pago.

**El último punto hay que aclararlo antes de programar.** No está claro si limita los medios de pago del comprador o solo el movimiento entre vendedor y plataforma. Si el comprador no pudiera pagar con tarjeta, el modelo no sirve tal como está. Probar en sandbox y consultar a Mercado Pago.

Opciones si no sirve: otro producto de Mercado Pago u otro proveedor, o cobrar todo y liquidar al organizador (implica mucha más carga fiscal, contable y legal; consultar antes).

Aislar los pagos detrás de una interfaz propia para poder cambiar de proveedor.

## Seguridad y antifraude

- QR con un identificador aleatorio o firmado, sin datos personales.
- Marcado de "usado" con una actualización atómica condicionada al estado "válido".
- Una captura de pantalla es copiable: vale el primer ingreso. Evaluar QR dinámico más adelante.
- Sin internet no se puede garantizar el uso único entre varios dispositivos. Para el MVP, exigir conexión y tener una lista de respaldo.
- Límite de pedidos en compra, login y validación.
- Secretos en variables de entorno, nunca en el repositorio.
