# Roadmap

## Por dónde empezar

Por el **riesgo más grande** (el cobro con comisión) y después por **un recorrido completo y mínimo**: crear evento → comprar → recibir QR → escanear.

No empezar por el diseño de la portada, la app móvil, las consumiciones ni el estacionamiento.

## Fases

Las fases avanzan por criterio de salida, no por fecha. Estimar plazos cuando se sepa cuántas personas y horas hay.

### Fase 0: validación
- Hablar con 3 a 5 boliches u organizadores: cómo venden hoy, qué comisión aceptan y cuándo necesitan cobrar.
- Prueba técnica de Mercado Pago: OAuth, cobro con comisión, tarjeta, webhook y devolución.
- Primera consulta con abogado y contador.

**Salida:** se sabe que se puede cobrar y repartir, y hay al menos un organizador interesado en probar.

### Fase 1: base técnica
Repositorio, proyecto Next.js, base de datos, CI, entorno de prueba, autenticación y roles.

**Salida:** un cambio mergeado se despliega solo al entorno de prueba.

### Fase 2: recorrido completo
Alta de evento, un tipo de ticket, compra en sandbox, email con QR y escáner web.

**Salida:** se compra y valida un ticket de punta a punta.

### Fase 3: listo para vender
Tandas, cupos con reserva, panel de ventas, devoluciones, cancelación de evento, requisitos legales, monitoreo y pruebas de carga.

**Salida:** checklist de [LEGAL.md](LEGAL.md) completa y prueba de sobreventa superada.

### Fase 4: piloto
Un evento real y chico con un organizador conocido, con alguien del equipo en la puerta y una lista de respaldo.

**Salida:** evento sin incidentes graves y feedback registrado.

### Fase 5: crecimiento
Consumiciones, estacionamiento, RRPP, cupones, app móvil de validación y reportes.
