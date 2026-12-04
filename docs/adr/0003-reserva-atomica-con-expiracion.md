# ADR-0003. Reserva atómica con expiración para no vender más de 500 boletas

**Estado:** propuesto (confirmar con el equipo) · 01-dic-2026

## Contexto

Es el reto de EventoYa: 5.000 personas piden 500 boletas en 60 segundos, y jamás se pueden confirmar 501 ventas. Si cada petición lee "quedan boletas" y luego escribe, dos compradores pueden obtener la misma boleta (condición de carrera). Con dos réplicas de la API, el control no puede vivir en la memoria de cada una.

## Decisión

El inventario se descuenta con una sola sentencia atómica en PostgreSQL, que resta una boleta solo si quedan disponibles. Crea una reserva temporal con expiración (5 minutos, por confirmar). Si el comprador no paga a tiempo, la boleta vuelve al inventario. Una sala de espera y la limitación de tasa controlan cuántas peticiones llegan a esa operación a la vez.

## Alternativas descartadas

- **Leer el inventario y luego escribirlo en otra operación:** permite la sobreventa en el pico.
- **Contador atómico en Redis como fuente de verdad:** es rápido, pero si Redis se reinicia se puede perder una venta. Redis queda para la lista de eventos y la sala de espera.
- **Bloqueo de la fila durante todo el pago:** evita la sobreventa, pero retiene la fila mientras la pasarela responde y serializa a los compradores.

## Criterio

RNF-02 (cero ventas por encima de 500 y un solo cobro por compra) y RNF-01 (p95 de la reserva menor a 500 ms). *(umbrales por confirmar)*

## Consecuencias aceptadas

- PostgreSQL concentra el pico de escrituras y puede ser el cuello de botella.
- Hace falta un proceso que libere las reservas expiradas.
- Los compradores que pierden la carrera reciben `409` (agotado).

## Reversión

Se reconsidera si en la prueba de carga el p95 de la reserva supera 500 ms de forma sostenida con 5.000 usuarios, o si se registra una sola venta por encima de la capacidad.