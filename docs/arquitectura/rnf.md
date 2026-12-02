# Requerimientos no funcionales de EventoYa

Pico de referencia: 5.000 compradores intentando comprar 500 boletas en 60 segundos, tres veces al ano. El pico ocurre dentro de una ventana de venta de 4 h (confirmar).

## Bases de calculo (confirmar con el grupo)

- 5.000 personas, 500 boletas, ventana de pico de 60 s.
- Cada persona hace 1 intento de reserva y refresca 12 veces por minuto. Cada refresco lee la lista de eventos y la disponibilidad.
- Latencia objetivo de reserva: 0,5 s. Latencia supuesta de la pasarela de pago: 2 s.

## Seis estimaciones de carga

| # | Estimacion | Calculo | Resultado |
|---|------------|---------|-----------|
| 1 | Intentos de reserva | 5.000 / 60 s | 83 por segundo (promedio; el arranque sera mas brusco) |
| 2 | Lecturas | 5.000 x 12 / 60 s = 1.000 refrescos/s, con 2 lecturas cada uno | 2.000 por segundo: 1.000 a Redis (lista) y 1.000 a PostgreSQL (disponibilidad) |
| 3 | Resultado de las reservas | 500 boletas frente a 5.000 intentos | 500 exitosas y 4.500 rechazadas (90 %) |
| 4 | Compras a procesar | Una por boleta, mas reintentos | Maximo 500 (8,3 por segundo si caen en 60 s) |
| 5 | Solicitudes de escritura en vuelo (Ley de Little) | 83 por segundo x 0,5 s | Unas 42 a la vez |
| 6 | Trabajadores de pago | 8,3 compras/s x 2 s de pasarela | 17 trabajadores concurrentes |

## Ocho requerimientos no funcionales

| # | Atributo | Metrica | Umbral | Condicion de carga | Verificacion | Consecuencia si no se cumple |
|---|----------|---------|--------|--------------------|--------------|------------------------------|
| RNF-01 | Rendimiento | p95 de POST /eventos/:id/reservas; p95 de GET /eventos; tiempo hasta ver la compra confirmada | < 500 ms (confirmar); < 200 ms (confirmar); 95 % en <= 10 s (confirmar) | 5.000 usuarios concurrentes durante el pico de 60 s | Prueba de carga (k6, confirmar) | El comprador abandona y se pierden ventas |
| RNF-02 | Consistencia e idempotencia | Boletas vendidas por encima de la capacidad; cobros por compra reintentada | 0 (maximo 500 ventas confirmadas); exactamente 1 cobro | 5.000 intentos simultaneos contra 500 boletas; misma Idempotency-Key repetida | Prueba de carga, conteo en PostgreSQL y prueba de reintentos | Sobreventa, doble cobro y reclamos |
| RNF-03 | Disponibilidad | Porcentaje de tiempo disponible | 99,5 % en la ventana de venta (hasta 72 s de caida en 4 h); 95 % mensual fuera de ella (confirmar) | Ventana de venta de 4 h, tres veces al ano | Monitoreo con Prometheus (confirmar) | Se pierde la venta del evento |
| RNF-04 | Escalabilidad | Factor de crecimiento soportado | 2 x (10.000 compradores y 1.000 boletas) (confirmar) | Pico duplicado | Prueba de carga con mas replicas | No se pueden hacer eventos mas grandes |
| RNF-05 | Seguridad | Puertos de base de datos y Redis alcanzables desde internet; secretos en el repositorio | 0 y 0 | Sistema desplegado en AWS | Test-NetConnection, revision del repositorio y de las reglas de red | Fuga de datos de compradores |
| RNF-06 | Recuperacion | Tiempo de restablecimiento (RTO) y perdida maxima de datos (RPO) | RTO <= 30 min y RPO <= 1 h (confirmar frecuencia del respaldo) | Perdida de la base de datos | Restaurar un respaldo y verificar los datos (evidencias/respaldo_restauracion.md) | Ventas perdidas sin forma de reconstruirlas |
| RNF-07 | Costo | Costo mensual de la infraestructura | <= 50 USD (confirmar) | Siempre encendido (38,79 USD estimados, confirmar contra evidencias/costos-escenario-A.pdf) y escalado programado (ADR 001, cifra pendiente) | Calculadora de AWS y factura | Se agotan los creditos de la cuenta |
| RNF-08 | Observabilidad | Tiempo para detectar un incidente | <= 2 min | Una replica de la API caida | Detener una replica y medir el tiempo hasta la alerta | Se descubre la caida por los compradores |

## Escenario completo (RNF-02)

- **Fuente:** 5.000 compradores.
- **Estimulo:** piden la ultima boleta a la vez.
- **Artefacto:** reserva atomica en PostgreSQL.
- **Entorno:** pico de venta de 60 s con la capacidad ya encendida.
- **Respuesta:** solo se confirman 500 ventas; el resto recibe 409 (agotado).
- **Medida:** cero ventas por encima de 500.

## Pendientes

- La disponibilidad (1.000 lecturas por segundo) compite con las reservas en PostgreSQL; evaluar una replica de lectura (confirmar).
- Duracion de la reserva temporal: 5 min (confirmar).
- Latencia real de la pasarela de pago (se supuso 2 s).
- Capacidad del pico encendida al menos 15 min antes de cada venta (confirmar, ADR 001).