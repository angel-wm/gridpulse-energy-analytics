# Reconstruir y revisar GridPulse

[English](../phase-8-release.md) · [Inicio en español](../../README.es.md)

Para reproducir el informe histórico en Windows, prepara Python 3.12,
las [dependencias fijadas de dbt](../../requirements-dbt-core.txt), la
[versión fijada de Google Cloud CLI (inglés)](../phase-1-foundation.md#google-cloud-cli-on-windows)
y Power BI Desktop. La prueba final usó Power BI Desktop 2.160.1151.0.

## Reproducir el informe

1. **Prepara los archivos de entrada.** Descarga los seis CSV Balance del
   [manifiesto de la EIA (inglés)](../validation/phase-0-eia930.md#reproduce-the-local-check).
   Comprueba sus huellas SHA-256 y genera el CSV histórico y el esquema
   explícito siguiendo la
   [guía de ingesta histórica (inglés)](../phase-4-modeling.md#prepare-the-historical-batch).
2. **Construye el modelo y exporta los datos.** Usa un Sandbox autorizado con
   facturación desvinculada y
   [acceso del operador sin claves (inglés)](../phase-2-ingestion.md#verify-the-project-and-operator).
   Sigue el [procedimiento de reconstrucción (inglés)](../phase-4-modeling.md#load-the-raw-table)
   y ejecuta la [exportación acotada (inglés)](../validation/phase-6-power-bi.md#reproduce-the-local-export).
   Verifica que la simulación de la consulta sea satisfactoria antes de
   ejecutarla con un límite de 10 MiB. Comprueba las 26.304 filas y la
   huella SHA-256 del CSV contra la [validación de la entrega](validacion.md).
3. **Actualiza Power BI.** Abre [GridPulse Color](../../powerbi/GridPulse%20Color.pbip)
   o el [diseño claro](../../powerbi/GridPulse.pbip). En Power Query, ajusta
   `CsvPath` para apuntar al CSV local verificado, aplica el cambio y
   actualiza el modelo. La ruta predeterminada es
   `C:\Users\Public\Documents\GridPulse\erco_hourly_2023_2025.csv`.
   Compara los resultados con los
   [cuatro escenarios DAX (inglés)](../validation/phase-6-power-bi.md#local-report-project).
   En Desktop, usa Ctrl + clic para accionar los botones de navegación del informe.

Para ejecutar las comprobaciones sin acceder al almacén, activa el entorno
de dbt con las versiones fijadas y ejecuta `python scripts/check_ci.py`.
El comando revisa los enlaces y la sintaxis de Python, y analiza las
configuraciones de dbt para los tres destinos. Consulta la
[evidencia de CI (inglés)](../validation/phase-7-ci-hardening.md).

## Actualizar Looker Studio

Usa el mismo CSV histórico verificado. Crea una fuente nueva con el
conector gratuito de carga de CSV y conserva la fuente anterior para poder
restaurarla. Antes de conectar el informe, verifica que tanto el recuento de
registros como el de horas UTC distintas devuelvan 26.304. Luego comprueba
los filtros y los indicadores de las tres páginas.
[Procedimiento y campos calculados (inglés)](../handoffs/phase-9-looker-studio.md#rebuild-and-refresh)

## Atribución de los datos

La fuente es la **U.S. Energy Information Administration (EIA),
archivos Balance del formulario EIA-930**. Se usaron seis archivos
semestrales de los años de reporte 2023 a 2025. El manifiesto registra sus
huellas exactas. Las capturas muestran datos ERCO de la EIA y el análisis
original de GridPulse del conjunto verificado el 25 de noviembre de 2026.
[Manifiesto de la EIA (inglés)](../validation/phase-0-eia930.md#reproduce-the-local-check)
· [Política de reutilización de la EIA (inglés)](https://www.eia.gov/about/copyrights_reuse.php)

La [licencia MIT](../../LICENSE) cubre el código y la documentación
originales de GridPulse. Los datos de la EIA y los recursos de Power BI
generados por Microsoft conservan sus propias condiciones. Los archivos
fuente, los CSV preparados, la caché de importación y las credenciales
locales quedan fuera de Git.

## Límites operativos

- El análisis histórico de ERCO usa las fechas de reporte de la EIA.
  Se diseñó para Power BI Desktop local en modo Import y se probó sin
  usar un servicio de publicación de pago.
- La tabla raw persistida y las vistas lógicas están sujetas a la
  caducidad del Sandbox. Para recuperarlas, usa los archivos verificados
  y el [procedimiento de recuperación (inglés)](../phase-5-quality.md#rehearse-a-rebuild-from-missing-objects).
  Las recargas consumen parte del límite acumulado de almacenamiento del
  Sandbox. En la validación final se reutilizó la tabla raw verificada y
  se reconstruyeron las vistas.
- Las métricas de error usan las horas con demanda y pronóstico. La
  cobertura del período completo fue del 99,73 %. Si el filtro deja
  solo horas sin ambas mediciones, las métricas de error quedan en blanco.
- El repositorio público incluye las capturas de Looker Studio. El informe
  editable está en la cuenta de su propietario.
  [Registro de la entrega de Looker Studio (inglés)](../handoffs/phase-9-looker-studio.md#delivery)
