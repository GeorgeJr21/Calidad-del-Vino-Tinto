# Calidad-del-Vino-Tinto
PROYECTO FINAL - ANALÍTICA DE DATOS EN DATABRICKS
=================================================

TÍTULO
Analítica de la calidad del vino tinto mediante PySpark, SQL y aprendizaje automático en Databricks

INTEGRANTES
- Jorge Rodas
- Eukaris Blanco
- Karen Sanchez
- Jorge Reyes
- Laura Castillo

OBJETIVO
Analizar las características fisicoquímicas de vinos tintos para identificar patrones asociados con la calidad, generar un dashboard para usuarios no técnicos y construir un modelo de clasificación en Databricks.

DATASET
- Nombre: Wine Quality - Red Wine
- Fuente: UCI Machine Learning Repository
- Archivo: data/winequality-red.csv
- Registros originales: 1599
- Registros duplicados eliminados: 240
- Registros finales: 1359
- Variables predictoras: 11
- Variable objetivo: quality
- DOI del dataset: 10.24432/C56S3T

ESTRUCTURA DEL REPOSITORIO
notebooks/
  01_ingesta_datos.ipynb
  02_limpieza_datos.ipynb
  03_analisis_exploratorio.ipynb
  04_analisis_sql.ipynb
  05_analitica_avanzada.ipynb
  06_preparacion_dashboard.ipynb

data/
  winequality-red.csv

documento/
  Articulo_Proyecto_Final_IEEE.pdf

apoyo_video/
  GUION_VIDEO.txt

README.txt
CHECKLIST_ENTREGA.txt

ORDEN DE EJECUCIÓN EN DATABRICKS
1. Subir winequality-red.csv al Workspace o a un volumen disponible.
2. Abrir 01_ingesta_datos.ipynb y ajustar la ruta del archivo CSV a la ubicación real.
3. Ejecutar 01_ingesta_datos.ipynb para comprobar carga, esquema y estadísticas.
4. Ejecutar 02_limpieza_datos.ipynb. Este notebook elimina duplicados, normaliza nombres y crea la tabla wine_quality_clean.
5. Ejecutar 03_analisis_exploratorio.ipynb para generar estadísticas y visualizaciones.
6. Ejecutar 04_analisis_sql.ipynb para realizar las consultas SQL.
7. Ejecutar 05_analitica_avanzada.ipynb para entrenar y evaluar Random Forest.
8. Ejecutar 06_preparacion_dashboard.ipynb para generar los indicadores y tablas que se usarán en el dashboard.

NOTA SOBRE LA RUTA DEL CSV
Los notebooks fueron ejecutados con una ruta del Workspace de Databricks. Antes de volver a ejecutarlos en otra cuenta, cambie la ruta por la ubicación donde se haya cargado el archivo winequality-red.csv.

RESULTADOS PRINCIPALES
- Total de vinos limpios: 1,359
- Calidad promedio: 5.62
- Alcohol promedio: 10.43
- pH promedio: 3.31
- Las calidades 5 y 6 representan 81.82 % de los registros.
- Exactitud del modelo Random Forest: 61.40 %
- F1 ponderado: 58.95 %
- Variables más importantes: alcohol, sulfatos y acidez volátil.

CONFIGURACIÓN SUGERIDA DEL DASHBOARD
Indicadores KPI:
1. Total de vinos.
2. Calidad promedio.
3. Alcohol promedio.
4. pH promedio.

Gráficos:
1. Barras: cantidad de vinos por calidad.
2. Línea o barras: alcohol promedio por calidad.
3. Barras: acidez fija promedio por calidad.
4. Histograma: distribución del alcohol.
5. Dispersión: alcohol frente a calidad.

Filtros:
1. Calidad.
2. Rango de alcohol.

PUBLICACIÓN DEL DASHBOARD
En Databricks: abrir el dashboard, seleccionar Publish, publicar con los permisos disponibles y utilizar Copy link. Pegar el enlace público en este espacio antes de la entrega:

LINK DEL DASHBOARD: https://dbc-02fe9e51-a816.cloud.databricks.com/dashboardsv3/01f17b9a0bd71e80841f501b3aa0c3a4/published?o=7474643890314088

PUBLICACIÓN EN GITHUB O GITLAB
Crear un repositorio y subir el contenido de esta carpeta. Verificar que los seis notebooks estén dentro de notebooks/ y que el PDF y README.txt sean visibles.

REFERENCIAS
[1] P. Cortez, A. Cerdeira, F. Almeida, T. Matos y J. Reis, “Wine Quality,” UCI Machine Learning Repository, 2009. doi: 10.24432/C56S3T.
[2] P. Cortez et al., “Modeling wine preferences by data mining from physicochemical properties,” Decision Support Systems, vol. 47, no. 4, pp. 547-553, 2009. doi: 10.1016/j.dss.2009.05.016.
