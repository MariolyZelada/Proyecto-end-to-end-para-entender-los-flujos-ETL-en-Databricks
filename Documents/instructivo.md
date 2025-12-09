# Instructivo de Ejecución del Pipeline ETL en Databricks

Este instructivo describe los pasos para ejecutar el pipeline ETL end-to-end desarrollado en Databricks, desde la ingesta de datos hasta la generación de métricas y visualizaciones.

---

## Requisitos Previos

Antes de iniciar, asegúrate de contar con:

1. **Cuenta de Databricks** activa y permisos para crear notebooks, jobs y tablas.  
2. **Cluster de Databricks** configurado y en ejecución (puede ser estándar o serverless).  
3. **Acceso al workspace** donde se importarán los notebooks y el archivo CSV con los datos de ejemplo.

---

## Paso 1: Importar Notebooks y Dataset

1. Crea una carpeta dentro del workspace de Databricks para organizar el proyecto, por ejemplo: /Workspace/Users/tu_usuario/ETL_Project/

2. Importa los notebooks del proyecto:  
- `00_create_data_bases.ipynb`  
- `01_data_ingestion.ipynb`  
- `02_data_cleaning.ipynb`  
- `03_gold_metrics.ipynb`  
- `data_visualization.ipynb`

3. Sube el archivo CSV con los datos de e-commerce dentro de la misma carpeta o en una subcarpeta de datos, por ejemplo: /Workspace/Users/tu_usuario/ETL_Project/data/ecomerce_sales.csv

---

## Paso 2: Crear Bases de Datos y Capas ETL

1. Ejecuta el notebook `01_create_data_bases.ipynb`, que se encarga de crear las tres bases de datos:  
- **bronze_ecommerce**  
- **silver_ecommerce**  
- **gold_ecommerce**
2. Esto garantiza que cada capa del pipeline tenga un espacio definido donde almacenar los datos.

---

## Paso 3: Configurar Job y Orquestación

1. Accede a la sección **Jobs** en Databricks y crea un nuevo Job para automatizar la ejecución del pipeline.  
2. Configura **tasks** (tareas) para cada notebook en el orden correcto:  
- `01_data_ingestion` → No depende de ninguna.  
- `02_data_cleaning` → Depende de `01_data_ingestion`.  
- `03_gold_metrics` → Depende de `02_data_cleaning`.  
3. Configura notificaciones por correo para recibir alertas al finalizar la ejecución del Job.

---

## Paso 4: Ejecución del Pipeline

1. Ejecuta el Job completo y verifica que cada tarea finalice correctamente.  
2. El pipeline realizará las siguientes acciones:  
- Ingesta de datos crudos en la **capa Bronze**.  
- Limpieza y transformación de datos en la **capa Silver**.  
- Cálculo de métricas y agregaciones en la **capa Gold**.  
3. Una vez finalizado, los datos y métricas estarán disponibles para exploración en Databricks.

---

## Paso 5: Visualización de Datos

1. Abre el notebook `data_visualization.ipynb`.  
2. Ejecuta las celdas para generar gráficos, tablas y análisis de las métricas calculadas por el pipeline.  
3. Esto permite interpretar las ventas, tendencias y cualquier otro indicador derivado de los datos.

---

## Autora

**Marioly Zelada**  
💼 *Data Engineer Jr*  
🔗 [LinkedIn](https://www.linkedin.com/in/marioly-zelada)
