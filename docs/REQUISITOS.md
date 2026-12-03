# Requisitos

Primera versión. Supuestos a confirmar: se opera en Argentina, en pesos, y el equipo de desarrollo es chico.

## Alcance del MVP

El MVP tiene que permitir **un evento real, de punta a punta**: publicarlo, venderlo, cobrarlo y validar el ingreso.

**Entra:** entradas generales por tipo y tanda, pago online, QR, escáner, panel de ventas.

**Queda afuera:** butacas numeradas, reventa, app en tiendas, venta en puerta, cuotas especiales, promotores (RRPP), múltiples monedas.

**Después del MVP:** consumiciones, estacionamiento, cupones, RRPP con link propio, transferencia de entradas.

El modelo de datos debe tratar entrada, consumición y estacionamiento como **tipos de producto** desde el principio, para no rehacerlo.

## Requisitos funcionales

### Organizador
- RF-01 Registrarse y completar datos fiscales (CUIT, razón social).
- RF-02 Vincular su cuenta de Mercado Pago.
- RF-03 Crear, editar, publicar, pausar y cancelar eventos.
- RF-04 Definir tipos de ticket con precio, cupo, fechas de venta y máximo por compra.
- RF-05 Ver ventas, ingresos, comisión e ingresos al evento.
- RF-06 Invitar validadores con acceso limitado a un evento.
- RF-07 Emitir entradas de cortesía.

### Comprador
- RF-10 Ver el evento desde un link, sin registrarse.
- RF-11 Comprar dejando nombre y email (cuenta opcional).
- RF-12 Ver el **precio final**, con el cargo por servicio incluido, antes de pagar.
- RF-13 Recibir los tickets por email y poder recuperarlos.
- RF-14 Pedir la revocación de la compra desde el botón de arrepentimiento, sin registrarse.

### Validación
- RF-20 Escanear un QR con la cámara del celular.
- RF-21 Mostrar claramente: válido, ya usado, anulado o de otro evento.
- RF-22 Impedir el doble ingreso aunque haya varios dispositivos.
- RF-23 Buscar por nombre o email si el comprador no tiene el QR.

### Administración
- RF-30 Aprobar o suspender organizadores.
- RF-31 Configurar la comisión (general y por organizador).
- RF-32 Anular tickets y gestionar devoluciones, con registro de quién lo hizo.

## Reglas de negocio

- Al iniciar el pago se reserva el cupo por tiempo limitado (propuesta: 10 minutos).
- El ticket se emite solo cuando el servidor confirma el pago, nunca por la redirección del navegador.
- Nunca se vende más que el cupo.
- Cancelar un evento anula sus tickets y abre el proceso de devolución.

## Requisitos no funcionales

- **Móvil primero.**
- **Picos de demanda:** soportar la apertura de una preventa sin sobreventa.
- **Puerta:** respuesta de validación en menos de 1 segundo con buena conexión. Definir qué pasa sin internet.
- **Seguridad:** HTTPS, no almacenar datos de tarjetas, roles por organizador, registro de acciones sensibles.
- **Disponibilidad:** sin despliegues viernes ni sábado por la noche.
- **Respaldo:** backups automáticos y una restauración probada antes de salir a producción.
