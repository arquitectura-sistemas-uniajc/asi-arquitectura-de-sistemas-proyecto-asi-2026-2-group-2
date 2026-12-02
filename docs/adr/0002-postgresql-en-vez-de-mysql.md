# ADR-0002. PostgreSQL como base de datos en lugar de MySQL

**Estado:** propuesto (confirmar con el equipo) · 01-dic-2026

## Contexto

EventoYa necesita garantizar que jamás se vendan más de 500 boletas aunque 5.000 personas las pidan a la vez, y no perder ninguna venta si algo falla. La guía del proyecto exige PostgreSQL en contenedor, con volumen persistente y respaldo restaurado y verificado. El equipo ya levantó PostgreSQL 17 con su volumen en el `docker-compose.yml`.

## Decisión

Se usa PostgreSQL como base de datos principal. El control del inventario se hace dentro de una transacción atómica en la misma base.

## Alternativas descartadas

- **MySQL:** también soporta transacciones, así que no hay una ventaja técnica que compense. La guía exige PostgreSQL y cambiarlo obliga a rehacer el compose, el respaldo y la evidencia que ya existen.
- **Redis como base principal:** es rápido, pero el inventario y las ventas deben ser durables. Si Redis se reinicia, se podría perder una venta.

## Criterio

RNF-02 (cero boletas vendidas por encima de la capacidad) y RNF-06 (recuperación: RPO y RTO). *(los números de los RNF siguen por confirmar)*

## Consecuencias aceptadas

- Toda reserva pasa por una operación en una sola base, que puede ser un cuello de botella en el pico. La sala de espera limita cuántas peticiones llegan.
- Con dos réplicas de la API, el estado vive en la base y no en memoria, por lo que la API debe dejar de usar datos en memoria.
- El respaldo y la restauración quedan a cargo del equipo.

## Reversión

Se reconsidera si el profesor permite otro motor y una prueba de carga muestra que PostgreSQL no sostiene 5.000 intentos simultáneos con la operación atómica dentro del umbral de RNF-01.