# GridPulse — Demanda eléctrica y precisión de los pronósticos

[English](README.md) · **Español**

[![Controles locales de GridPulse en main](https://github.com/angel-wm/gridpulse-energy-analytics/actions/workflows/local-checks.yml/badge.svg?branch=main&event=push)](https://github.com/angel-wm/gridpulse-energy-analytics/actions/workflows/local-checks.yml?query=branch%3Amain+event%3Apush) [![Python 3.12 para los controles locales](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)](#flujo-de-datos-y-controles) [![Licencia MIT](https://img.shields.io/badge/Licencia-MIT-blue)](LICENSE)

GridPulse es un proyecto de portafolio de ingeniería analítica que utiliza
datos horarios de **EIA-930** para el área de balance ERCO, en Texas,
de 2023 a 2025. BigQuery Sandbox y dbt Core permiten validar y modelar los
datos históricos. Power BI Desktop presenta la entrega principal en dos
diseños interactivos. Looker Studio explora la misma exportación verificada
en tres páginas.

**Estado: terminado y publicado.** El [estado del proyecto](CURRENT_STATE.md) confirma el cierre de la entrega en Power BI y del informe de tres páginas de Looker Studio basado en el CSV verificado.

## Panel de Power BI

Las dos páginas muestran cuándo alcanza su máximo la demanda y dónde se
concentran los mayores errores del pronóstico del día anterior. Ambas se
pueden filtrar por fecha de reporte de la EIA y hora local.

![Página de patrones de demanda de GridPulse Color](docs/assets/gridpulse-demand-canvas.png)

![Página de precisión del pronóstico de GridPulse Color](docs/assets/gridpulse-forecast-canvas.png)

**Abre un informe editable en Power BI Desktop.**
[GridPulse Color](powerbi/GridPulse%20Color.pbip) y el
[diseño claro original](powerbi/GridPulse.pbip) comparten el mismo modelo.
Para actualizar cualquiera de los dos, sigue la
[guía de reconstrucción y actualización](docs/es/reproduccion.md#reproducir-el-informe).

## Panel de Looker Studio

El informe usa el conector gratuito de CSV.

### Overview · Resumen

Indicadores principales, demanda mensual y error del pronóstico por hora.

![Resumen de demanda y precisión del pronóstico de ERCO en Looker Studio](docs/assets/gridpulse-looker-overview.jpg)

### Demand patterns · Patrones de demanda

Las diez fechas con los mayores picos horarios y el perfil de demanda por hora local.

![Ranking de picos diarios y perfil de demanda por hora](docs/assets/gridpulse-looker-demand.jpg)

### Forecast diagnostics · Diagnóstico del pronóstico

Error absoluto medio y sesgo mensuales, proporción de sobreestimaciones por hora
y recuento de horas sin ambas mediciones.

![Error y sesgo mensuales y proporción de sobreestimaciones por hora](docs/assets/gridpulse-looker-forecast.jpg)

Consulta la [guía de Looker Studio](docs/handoffs/phase-9-looker-studio.md)
y la [revisión del informe](docs/validation/phase-9-looker-studio.md#november-28-portfolio-review).

## Hallazgos

| Indicador | Resultado verificado |
| --- | ---: |
| Registros horarios | 26.304 |
| Horas con demanda y pronóstico | 26.232 (99,73 %) |
| Pico de demanda observado | 85.544 MW el 20 de agosto de 2024 |
| Error absoluto medio del pronóstico del día anterior | 1.268,0 MW |
| Diferencia media entre pronóstico y demanda | +374,6 MW |

El sesgo positivo indica que, en las horas con ambas mediciones, el
pronóstico sobreestimó la demanda en promedio. El panel muestra cómo varía
el error absoluto según el mes y la hora local. Los resultados corresponden
al conjunto histórico de ERCO analizado.

## Flujo de datos y controles

    Seis archivos Balance de EIA-930 → CSV de ERCO verificado → tabla raw de BigQuery
        → vistas de dbt para staging y hechos horarios → exportación CSV acotada
        → modelo compartido en modo Import y dos informes de Power BI

Python comprueba las huellas de los archivos de origen y prepara los datos
para BigQuery. dbt comprueba la unicidad en UTC, la cobertura del origen, las
horas de reporte y la coherencia entre la tabla raw y la vista de hechos.
Power BI usa un calendario y medidas DAX para resumir la cobertura, el pico
observado y el error de pronóstico.

BigQuery Sandbox funcionó con la facturación desvinculada. Los informes se
actualizaron en Power BI Desktop. GitHub Actions utiliza el mismo
[comando de comprobación sin conexión al almacén](scripts/check_ci.py) que se
probó desde un clon limpio. Terraform y la integración continua con acceso a
la nube se aplazaron para el entorno de un solo Sandbox.
Consulta los [resultados y límites de la validación](docs/es/validacion.md).

## Documentación en español

| Para consultar | Documento |
| --- | --- |
| Alcance, arquitectura y decisiones | [Diseño técnico](docs/es/diseno.md) |
| Estado de la entrega y resultados por fase | [Estado del proyecto](docs/es/estado.md) |
| Cómo reconstruir y actualizar los informes | [Guía de reproducción](docs/es/reproduccion.md) |
| Evidencia de Power BI y Looker Studio | [Validación de la entrega](docs/es/validacion.md) |

Los documentos en español enlazan a los procedimientos y registros originales
en inglés para consultar comandos, criterios y evidencia detallada.

## Cómo se documenta el proyecto

GridPulse usa la [convención AI Repository Context (inglés)](REPO_CONTEXT.md)
para dar continuidad al trabajo entre sesiones y herramientas. El repositorio
es la fuente oficial del alcance, las decisiones, el estado, las autorizaciones
y la evidencia. El [proyecto de Jira](https://angel231995.atlassian.net/browse/GRID)
registra épicas y tareas. El inicio y cierre de cada fase siguen las
[reglas del proyecto (inglés)](ROADMAP.md#phase-rules).

Los traspasos entre fases están en [docs/handoffs](docs/handoffs) y la
evidencia en [docs/validation](docs/validation), ambos en inglés. La
[pauta de legibilidad del repositorio (inglés)](.agents/skills/repository-documentation-readability/SKILL.md)
orienta la presentación. Las reglas y la arquitectura propias de GridPulse
rigen el contenido.

## Licencia

La [licencia MIT](LICENSE) cubre el código y la documentación originales de
GridPulse. Los datos de origen y los materiales de terceros conservan sus
propias condiciones. Consulta la
[atribución y las condiciones de reutilización](docs/es/reproduccion.md#atribución-de-los-datos).
