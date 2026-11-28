# Diseño técnico de GridPulse

[Inicio en español](../../README.es.md) · [Arquitectura original en inglés](../../ARCHITECTURE.md)

## Pregunta de negocio

Un analista de operaciones de la red puede usar el informe para identificar
picos de demanda en ERCO, localizar los meses y horas con mayor error y
determinar si el pronóstico tiende a sobreestimar o subestimar la demanda.
El alcance es histórico, con datos de reporte de 2023 a 2025. El proyecto
evalúa el pronóstico del día anterior publicado por la EIA.
[Especificación original (inglés)](../../PROJECT_SPEC.md)

| Indicador | Cálculo para los filtros seleccionados |
| --- | --- |
| Pico observado (MW) | Mayor demanda media horaria entre las horas con una medición disponible. |
| Error absoluto medio (MW) | Promedio de la diferencia absoluta entre pronóstico y demanda en las horas con ambos valores. |
| Sesgo del pronóstico (MW) | Promedio de pronóstico menos demanda en esas mismas horas. Un valor positivo indica sobreestimación media. |
| Cobertura | Horas con ambos valores divididas entre las horas de reporte esperadas. |

La clave de cada fila es la hora UTC de fin del intervalo. El informe usa
la fecha de reporte de la EIA y la hora local de inicio del intervalo para
filtrar. Las dos ocurrencias de una hora local repetida por el cambio de
horario comparten el mismo grupo local y conservan claves UTC distintas.
Las mediciones ausentes se conservan como nulas. Para agregar el error se
usan las horas individuales o sus sumas y recuentos, de modo que cada hora
con ambos valores tenga el mismo peso.

## Componentes de la entrega

| Componente | Función |
| --- | --- |
| EIA-930 y Python | Seis archivos semestrales aportan los datos. Python comprueba sus SHA-256 y genera un CSV de ERCO con un esquema explícito. |
| BigQuery Sandbox | Una tabla raw persistida conserva los campos de origen. La carga histórica se hace por lote. |
| SQL y dbt Core | Una vista de staging expone los campos de origen. La vista de hechos horarios deriva la hora local, el indicador de par y los errores. Las pruebas verifican el grano, la cobertura y la conciliación. |
| Exportación | Una consulta con límite de 10 MiB genera el CSV verificado que consume el informe. |
| Power BI Desktop | El modelo Import une las observaciones con un calendario y usa DAX para calcular los indicadores. Los dos diseños de informe comparten el modelo semántico. |
| Looker Studio | El informe opcional usa la misma exportación con el conector gratuito de CSV y organiza el análisis en tres páginas. |
| GitHub Actions | Ejecuta comprobaciones estáticas y analiza los destinos de dbt sin conectarse al almacén. |

La tabla raw se mantuvo sin particionar debido al tamaño del lote. Las
vistas lógicas reutilizan esa tabla y evalúan sus consultas al acceder a
ellas. El flujo histórico implementado no requirió una capa intermedia.
[Procedimiento de modelado (inglés)](../phase-4-modeling.md)

## Decisiones de diseño

- **Fuente y alcance.** EIA-930 proporciona datos horarios de demanda y
  pronóstico para el análisis histórico de ERCO. El piloto de un mes
  precedió a la carga completa. [D-022](../../DECISIONS.md#d-022--use-eia-930-as-the-primary-energy-data-source)
  · [D-023](../../DECISIONS.md#d-023--analyze-erco-demand-and-forecast-accuracy-for-20232025)
- **Procesamiento por lotes.** La preparación local limita el lote a ERCO
  y el esquema explícito conserva la estructura necesaria para conciliar
  cada fila. El flujo se ajusta a las operaciones admitidas por Sandbox.
  [D-024](../../DECISIONS.md#d-024--prepare-a-bounded-eia-930-batch-locally-for-bigquery)
  · [D-021](../../DECISIONS.md#d-021--prefer-batch-first-sandbox-compatible-transformations-and-document-migration)
- **Acceso y coste.** La facturación permanece desvinculada. La operación
  usa una identidad humana y suplantación de una cuenta de servicio con
  credenciales de corta duración. Para el único Sandbox se eligió una
  configuración manual y se aplazó Terraform.
  [D-013](../../DECISIONS.md#d-013--require-zero-billing-not-just-low-expected-usage)
  · [D-026](../../DECISIONS.md#d-026--use-a-manual-bootstrap-for-the-single-sandbox)
  · [D-027](../../DECISIONS.md#d-027--use-one-human-login-with-keyless-service-account-impersonation)
- **Entrega de BI.** Power BI completa la entrega principal en la fase 8.
  La fase 9 se autorizó por separado y validó la carga de un CSV acotado
  en Looker Studio. [D-020](../../DECISIONS.md#d-020--complete-the-sandbox-project-first-make-looker-studio-an-optional-final-experiment)

Consulta el [registro de decisiones (inglés)](../../DECISIONS.md) para ver
el contexto completo, las consecuencias y qué decisiones sustituyen a otras.
