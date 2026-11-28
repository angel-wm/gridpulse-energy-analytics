# Validación de la entrega — fase 8

[English](../validation/phase-8-release.md) · [Inicio en español](../../README.es.md)

Validación del 26 de noviembre de 2026 sobre la base del cierre de
la fase 7, `4d95e47`.

| Etapa | Evidencia observada |
| --- | --- |
| Origen | Los seis archivos de la EIA coincidieron con el manifiesto. La preparación local reprodujo 26.304 filas raw con SHA-256 `3e7100ebb785ac817864a30286a52cc999bc686113ab2b6f11d19bf3b8a56760`. |
| Almacén | dbt Core 1.12.7 con el adaptador BigQuery 1.12.4 construyó dos vistas y superó las seis pruebas históricas. Los trabajos `6b2b1073-0a2e-4000-9192-e8eaa37bd61e` (staging) y `222b8dce-fe7b-4a09-acbe-898424850649` (hechos) procesaron cero bytes de datos al definirlas. |
| Exportación | La simulación y el trabajo `gridpulse_phase8_export_9dd0a2aee62e4588a098dff01da0f32f` procesaron 2.287.296 bytes cada uno, con un límite de 10 MiB. El CSV pasó la validación. |
| Conciliación | Las 26.304 filas coincidieron con los ocho campos originales de la EIA. El CSV de consumo coincidió byte a byte con el de la fase 6. |
| Power BI | El clon limpio carecía de caché de importación. Se cambió únicamente su parámetro local `CsvPath`. Power BI Desktop abrió GridPulse Color, actualizó Calendar y Hourly, y devolvió los valores esperados en los cuatro escenarios DAX. |
| Coste | El proyecto dedicado tenía la facturación deshabilitada y carecía de cuenta de facturación vinculada antes y después de los trabajos. Desktop y la comprobación de CI se ejecutaron localmente. Los envíos privados de esta validación omitieron la ejecución alojada de GitHub Actions. El coste de estas actividades fue de 0 USD. |

El CSV de consumo pesa 2.746.594 bytes y su SHA-256 es
`f60458ea7e18273df28baaca2cbc3d8ef41b6aa1984761f374fa88dce4477d9f`.
Contiene 26.232 horas con ambas mediciones y 26.304 claves UTC. En Power BI,
el pico histórico fue de 85.544 MW el 20 de agosto de 2024. El error absoluto
medio fue de 1.268,017726 MW, el sesgo de +374,605558 MW y la cobertura del
99,726277 %. Los filtros de marzo y de la hora local 17, y el caso sin horas
con ambas mediciones, coincidieron con la
[evidencia DAX de la fase 6 (inglés)](../validation/phase-6-power-bi.md#local-report-project).

## Alcance y límites

El ensayo de entrega regeneró el CSV raw localmente y lo concilió fila a fila
con la salida del almacén. Reutilizó la tabla raw persistida para evitar otra
carga. La [evidencia de fase 4 (inglés)](../validation/phase-4-modeling.md)
documenta la creación de la tabla y la
[de fase 5 (inglés)](../validation/phase-5-quality.md) registra una prueba
acotada de reconstrucción de objetos faltantes. La cifra de bytes facturables
de BigQuery mide el uso. El criterio de coste en esta ejecución fue haber
verificado que no había una cuenta de facturación vinculada.

La [guía de reproducción](reproduccion.md) reúne entradas, procedimientos,
informes, atribución y límites. Las capturas de Power BI proceden de la
revisión visual de la fase 6 con datos reales. La evidencia anterior
corresponde al ensayo de entrega de la fase 8.

## Revisión de Looker Studio

El 28 de noviembre de 2026, los 180 valores graficados y los diez picos
del ranking coincidieron con los cálculos independientes sobre el mismo CSV.
La escala automática mostró los 13.174 MW de error del 8 de julio de 2024.
La revisión también confirmó que los filtros distinguen un recuento de cero
de una selección sin mediciones.
[Evidencia detallada (inglés)](../validation/phase-9-looker-studio.md#november-28-portfolio-review)
· [Capturas de las tres páginas](../../README.es.md#panel-de-looker-studio)
