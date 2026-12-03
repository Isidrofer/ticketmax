# Backlog

Prioridad: **P0** bloquea el avance, **P1** necesario para el piloto, **P2** posterior.
Tamaño relativo: S, M, L. Conviene pasar cada ítem a un issue de GitHub.

## Fase 0: validación

| ID | Tarea | Prioridad | Tamaño |
|---|---|---|---|
| T-001 | Entrevistar de 3 a 5 organizadores | P0 | M |
| T-002 | Prueba de Split de Pagos en sandbox (tarjeta, comisión, webhook, devolución) | P0 | M |
| T-003 | Definir comisión y quién la paga | P0 | S |
| T-004 | Consulta legal y contable | P0 | M |
| T-005 | Verificar disponibilidad del nombre y dominio | P0 | S |

## Fase 1: base

| ID | Tarea | Prioridad | Tamaño |
|---|---|---|---|
| T-101 | Crear repo privado y proteger `main` | P0 | S |
| T-102 | Proyecto Next.js + TypeScript + Tailwind | P0 | S |
| T-103 | PostgreSQL + Prisma y esquema inicial | P0 | M |
| T-104 | CI: lint, tipos, tests y build | P0 | S |
| T-105 | Despliegue a entorno de prueba | P0 | S |
| T-106 | Autenticación y roles | P0 | M |

## Fase 2: recorrido completo

| ID | Historia | Criterio de aceptación | Prioridad | Tamaño |
|---|---|---|---|---|
| H-201 | Como organizador creo y publico un evento | Tiene link público | P0 | M |
| H-202 | Como organizador defino un tipo de ticket | Precio y cupo obligatorios | P0 | S |
| H-203 | Como organizador vinculo Mercado Pago | Credenciales guardadas cifradas | P0 | M |
| H-204 | Como comprador pago un ticket | Se emite solo con pago confirmado por el servidor | P0 | L |
| H-205 | Como comprador recibo el QR por email | Un QR distinto por ticket | P0 | M |
| H-206 | Como validador escaneo un QR | El segundo escaneo se rechaza | P0 | M |

## Fase 3: listo para vender

| ID | Historia | Prioridad | Tamaño |
|---|---|---|---|
| H-301 | Reserva de cupo con vencimiento, sin sobreventa | P0 | M |
| H-302 | Precio final con cargo por servicio visible desde el principio | P0 | S |
| H-303 | Botón de arrepentimiento con código de seguimiento | P0 | M |
| H-304 | Términos, privacidad y consentimientos | P0 | M |
| H-305 | Cancelación de evento y devoluciones | P0 | L |
| H-306 | Panel de ventas del organizador | P1 | M |
| H-307 | Tandas de venta | P1 | M |
| H-308 | Entradas de cortesía | P1 | S |
| H-309 | Administración: organizadores y comisiones | P1 | M |
| H-310 | Monitoreo, backups y prueba de restauración | P0 | M |
| H-311 | Prueba de carga y de sobreventa | P0 | M |

## Más adelante

| ID | Idea | Prioridad |
|---|---|---|
| F-401 | Consumiciones con canje en barra y control de edad | P2 |
| F-402 | Estacionamiento | P2 |
| F-403 | RRPP con link y comisión propia | P2 |
| F-404 | Cupones | P2 |
| F-405 | Transferencia de entradas | P2 |
| F-406 | App de validación con modo sin conexión | P2 |
| F-407 | Butacas numeradas | P2 |

## Definición de "terminado"

Código revisado, tests en verde, probado en el celular, sin secretos en el repo y documentación actualizada.
