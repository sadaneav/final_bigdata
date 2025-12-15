# Proyecto: Pipeline de Big Data y Dashboard de Emergencias con PySpark

Este repositorio contiene la implementación de un pipeline de procesamiento de datos distribuidos utilizando **Apache Spark (PySpark)**, diseñado para la ingesta, limpieza, transformación y visualización de datos de emergencias en Bogotá.

## 1. Instrucciones de Despliegue

### Requisitos Previos

- Cuenta de Google (para Google Colab) o acceso a Databricks Community Edition.
- Dataset de emergencias cargado en Google Drive o DBFS (Databricks File System).
- Python 3.7+

## 2. Instalación de Librerías

El notebook incluye la instalación automática de las dependencias necesarias. Si se ejecuta en un entorno local, ejecutar:

```bash
pip install pyspark plotly pandas ipywidgets

 3. Ejecución del Código

     Carga de Datos: Subir el archivo .csv (24mesesunidos.csv) a la carpeta raíz de Google Drive o al almacenamiento de Databricks.

     Abrir Notebook: Importar el archivo finalpysparkproyecto.ipynb.

     Montar Unidad: Si usa Colab, permitir el acceso a Google Drive cuando la celda lo solicite.

     Ejecutar Todo: Ir a Entorno de ejecución > Ejecutar todas.

     Interactuar: Dirigirse a la celda final para usar los controles del Dashboard (Selectores de fecha y localidad).

4. Justificación Técnica y Optimizaciones

     Para garantizar un rendimiento escalable y cumplir con los estándares de Big Data, se aplicaron las siguientes estrategias en el código:

       A. Uso de Broadcast Join

     Implementación: Se utilizó broadcast(df_pequeno) al cruzar el dataset principal de incidentes (millones de filas) con tablas de referencia (mapas de códigos de localidad).

Por qué: El Broadcast Join envía una copia completa de la tabla pequeña a la memoria RAM de cada nodo trabajador. Esto evita el costoso movimiento de datos (Shuffle) del dataset grande a través de la red, reduciendo drásticamente el tiempo de ejecución del JOIN.

      B. Estrategia de Particionamiento

      Implementación: Al guardar los datos procesados en formato Parquet, se utilizó .partitionBy("LOCALIDAD").

Por qué: Particionar por una columna de alta cardinalidad y uso frecuente en filtros (como Localidad) permite que Spark lea solo las subcarpetas necesarias durante las consultas (Partition Pruning), ignorando los datos irrelevantes y optimizando la lectura I/O.
```
