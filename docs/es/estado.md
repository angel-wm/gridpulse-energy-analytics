# Estado de GridPulse

[Inicio en español](../../README.es.md) · [Estado oficial en inglés](../../CURRENT_STATE.md)

La fase 8 cerró la entrega principal de GridPulse tras reproducir el flujo
histórico de 2023 a 2025 hasta Power BI Desktop. La fase 9 cerró el
experimento opcional de Looker Studio con tres páginas que usan la misma
exportación verificada. Todas las fases autorizadas están cerradas.
El repositorio público reúne la documentación y las capturas de ambos informes.
[Estado oficial (inglés)](../../CURRENT_STATE.md#state)

## Resultados por fase

| Fase | Resultado registrado | Evidencia original en inglés |
| --- | --- | --- |
| 0 · Diseño | Se definieron el modelo horario, la exportación, la recuperación y el diseño de coste cero. Las verificaciones locales confirmaron las 26.304 horas distintas, las 26.232 con ambas mediciones y las 743 filas del piloto. | [Cierre del diseño](../validation/phase-0-closeout.md) |
| 1 · Entorno | Se comprobaron las herramientas locales, la facturación desvinculada del Sandbox, los permisos del operador sin claves permanentes y el flujo estático de GitHub Actions. | [Validación del entorno](../validation/phase-1-foundation.md) |
| 2 · Ingesta | La carga piloto de marzo de 2025 y su reemplazo acotado coincidieron con el esquema y las comprobaciones de origen. El piloto contiene 743 filas de ERCO en la región `US`. | [Validación de ingesta](../validation/phase-2-ingestion.md) |
| 3 · Análisis piloto | BigQuery verificó 743 horas con ambos valores, un pico de 62.827 MW, un error absoluto medio de 1.034,649 MW y un sesgo de +505,580 MW. El CSV y Power BI coincidieron con la consulta nativa. La vista de staging pasó tres pruebas de dbt. | [Resultados del piloto](../validation/phase-3-analytics.md) |
| 4 · Modelo histórico | La tabla raw y la vista de hechos históricos contienen 26.304 horas UTC distintas, con 26.232 pares. Las cinco pruebas de dbt pasaron y se conciliaron las métricas, el cambio de hora y los valores faltantes. | [Validación del modelo](../validation/phase-4-modeling.md) |
| 5 · Calidad y rendimiento | Pasaron seis pruebas históricas. El catálogo local confirmó el linaje. Las tres consultas equivalentes de indicadores procesaron 420.096 bytes cada una. La recuperación aislada restauró las 743 horas y los indicadores del piloto. | [Calidad y recuperación](../validation/phase-5-quality.md) |
| 6 · Power BI | El CSV preparado coincidió con las horas y métricas históricas. Los dos diseños de informe devolvieron los resultados esperados en los cuatro escenarios DAX y se revisaron en Desktop. | [Evidencia de Power BI](../validation/phase-6-power-bi.md) |
| 7 · CI y permisos | La comprobación sin acceso a la nube pasó desde un clon limpio. Un enlace local roto produjo un fallo antes de iniciar dbt. La auditoría confirmó el alcance del operador y la ausencia de claves administradas por el usuario. | [Comprobaciones de CI y acceso](../validation/phase-7-ci-hardening.md) |
| 8 · Entrega | Se reconstruyeron las vistas, pasaron seis pruebas y el CSV coincidió byte a byte con el de la fase 6. Una copia limpia de Power BI se actualizó y devolvió los cuatro resultados DAX esperados. | [Validación en español](validacion.md) |
| 9 · Looker Studio | Se comprobaron las tres páginas, los filtros y las selecciones sin mediciones. Los 180 valores graficados y los diez picos del ranking coincidieron con el CSV. | [Revisión del informe](validacion.md#revisión-de-looker-studio) |

## Condiciones de operación

El proyecto requiere **0 USD en cargos reales**. La ruta verificada utiliza
BigQuery Sandbox con la facturación desvinculada y Power BI Desktop local.
Looker Studio usa el conector gratuito de CSV.
[Traspaso de la entrega principal (inglés)](../handoffs/phase-8-release.md)
