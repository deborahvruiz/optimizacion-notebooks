# Optimización de Notebooks para Análisis de Riesgo Financiero

Este repositorio contiene un notebook de ejemplo que simula un entorno de datos bancarios con el objetivo de demostrar buenas prácticas para revisar y optimizar notebooks utilizados en análisis de datos financieros.

El proyecto incluye:

- generación de datos sintéticos del sector bancario
- almacenamiento en formato Parquet
- particionamiento de datos
- joins entre diferentes entidades financieras
- análisis del plan de ejecución de Spark
- validaciones de calidad de datos
- detección de valores atípicos en transacciones

## Dataset simulado

Se generan datasets sintéticos que representan entidades típicas del sector bancario:

- clientes (customers)
- cuentas (accounts)
- créditos (loans)
- transacciones (transactions)

Estos datasets permiten simular escenarios de análisis de riesgo financiero.

## Tecnologías utilizadas

- PySpark
- Pandas
- NumPy
- Jupyter Notebook

## Temas cubiertos

El notebook incluye ejemplos de:

- optimización de joins
- broadcast joins
- operaciones de shuffle
- particionamiento de datos
- análisis de planes de ejecución
- validaciones de calidad de datos
- detección de outliers

## Objetivo

El objetivo de este proyecto es mostrar cómo se pueden revisar y optimizar notebooks utilizados en entornos de procesamiento de datos financieros, aplicando buenas prácticas tanto a nivel técnico como de calidad de datos.
