# Proyecto End-to-End ETL en Databricks

Este proyecto consiste en un pipeline ETL **end-to-end** desarrollado en Databricks, cuyo objetivo fue familiarizarme con la plataforma, los notebooks, los jobs y el catálogo de datos, comprendiendo cómo se construyen y orquestan pipelines desde la ingesta hasta las métricas finales.

El proyecto utiliza un **dataset simulado de transacciones de e-commerce**, que contiene información sobre ventas de productos, clientes, métodos de pago y estados de las órdenes. Aunque los datos son ficticios, permiten ilustrar claramente las etapas de un flujo ETL completo y la transformación de la información en distintas capas: Bronze, Silver y Gold.

![Datasets](Documents/Data.jpg)

---

## Flujo del Proyecto

El pipeline ETL se estructura en **tres capas principales**:

| Capa   | Función                                                                 |
|--------|------------------------------------------------------------------------|
| Bronze | Almacena los datos crudos tal como se obtienen del CSV.                 |
| Silver | Almacena los datos transformados y limpios, listos para análisis.       |
| Gold   | Almacena métricas y agregaciones derivadas, como ventas diarias.       |

Este flujo asegura que cada capa cumpla un propósito específico y permite la trazabilidad de los datos desde su estado original hasta las métricas finales.

---

## Notebooks

El proyecto se organiza en notebooks con responsabilidades definidas:

| Notebook                 | Función                                                                 |
|--------------------------|------------------------------------------------------------------------|
| 01_data_ingestion.ipynb  | Ingesta de los datos crudos desde CSV a la capa Bronze.                |
| 02_data_cleaning.ipynb   | Limpieza y transformación de los datos para la capa Silver.            |
| 03_gold_metrics.ipynb    | Generación de métricas y agregaciones en la capa Gold.                 |
| visualizacion.ipynb      | Exploración y visualización de resultados del pipeline.                |

---

## Job y Orquestación

Se creó un **Job en Databricks** que ejecuta los notebooks en secuencia, estableciendo dependencias entre ellos. Esto asegura que cada notebook se ejecute solo cuando la etapa anterior haya finalizado correctamente.  

Al finalizar la ejecución, se envía una **notificación por correo**.  

Diagrama del Job:

![Diagrama del Job](Documents/Job_etl_ecommerce.jpg)  
![Diagrama del Job](Documents/Job.jpg)

---

## Tecnologías Utilizadas

| Tecnología   | Uso en el proyecto                                           |
|-------------|-------------------------------------------------------------|
| Databricks  | Plataforma principal para notebooks, jobs y catálogo.       |
| Spark SQL   | Consultas y transformaciones de datos.                      |
| PySpark     | Limpieza y transformación de datos.                         |
| CSV         | Fuente de datos de ejemplo.                                  |

---

## Visualización de Datos

Los resultados procesados se pueden explorar en el notebook de visualización, donde se generan gráficos y tablas para interpretar las ventas y tendencias:

![Visualización de datos](Documents/visualization.jpg)

---

## Aprendizajes y Conclusiones

Este proyecto permitió:

- Comprender la **orquestación de notebooks y jobs** en Databricks.  
- Familiarizarme con el **workspace, el catálogo de datos y las capas ETL**.  
- Entender la **gestión de dependencias** dentro de pipelines de datos.  
- Obtener experiencia práctica en la construcción de un **pipeline ETL end-to-end**, aunque con un dataset pequeño y sin optimizaciones avanzadas.

A pesar de las limitaciones del dataset, este proyecto consolidó conocimientos clave y sentó las bases para futuros proyectos más complejos de ingeniería de datos.

---

## Instrucciones de Ejecución

[Ver instructivo de ejecución](/Documents/instructivo.md)

---

## Autora

**Marioly Zelada**  
💼 *Data Engineer Jr*  
🔗 [LinkedIn](https://www.linkedin.com/in/marioly-zelada)

