
# Proyecto FLEX — Alcance y planificación

**Equipo 6**
- Elisheba Hannai Trejo Leyva
- Héctor Kenneth Ramos Velázquez
- Mateo Arminio

**Estado:** Planeación del primer avance  
**Última actualización:** 14 de octubre de 2026

## 1. Contexto

El proyecto consiste en analizar registros históricos de mantenimiento y tiempos de paro de equipos industriales de FLEX.

Durante las sesiones de preguntas, FLEX indicó que uno de sus principales intereses es identificar equipos que requieren atención mediante el análisis de patrones de fallas.

## 2. Datos disponibles

### Clasificacion de Tickets 2021.xlsm
Contiene información detallada sobre tickets de mantenimiento, incluyendo equipos, fechas, descripciones de trabajos y clasificaciones.

### Resumen Downtime Current.xlsx
Contiene registros resumidos de paros, duración de los eventos y clasificaciones asociadas.

El segundo archivo fue generado a partir de información procesada del primero, por lo que no deben considerarse fuentes independientes.

Ambos archivos son confidenciales y deben mantenerse fuera del repositorio remoto.

## 3. Requerimientos conocidos

### Solicitados por el profesor

- Realizar análisis exploratorio de datos (EDA).
- Presentar estadísticas, gráficas e interpretaciones.
- Identificar variables y posibles métodos de análisis.
- Formular preguntas para FLEX.
- Explorar técnicas estadísticas y de aprendizaje automático.

### Actividad adicional

Se solicitó implementar un algoritmo que clasifique los textos de la columna Q en las categorías de la columna AB del archivo de tickets.

Se desarrolló un prototipo de clasificación supervisada utilizando TF-IDF y LinearSVC, con dos experimentos documentados.

### Confirmado por FLEX

- El campo Downtime se expresa en horas.
- El interés principal es identificar equipos que requieren atención.
- FLEX analiza tanto el impacto de los paros como la recurrencia de fallas.
- Los equipos no operan necesariamente durante las mismas horas.
- Los eventos de mantenimiento correctivo y cambio de modelo pueden incluir fallas reales.
- Los registros de almacén o refacciones no necesariamente representan fallas de equipos.
- Algunas columnas contienen información incompleta o problemas de captura.

## 4. Objetivo propuesto por el equipo

Analizar los patrones históricos de frecuencia, duración y recurrencia de fallas para caracterizar los equipos y explorar cuáles podrían requerir mayor atención.

Este objetivo constituye una propuesta de trabajo y está sujeto a revisión con el profesor.

## 5. Metodología propuesta

### Etapa 1. Preparación de datos
- Revisar valores faltantes y duplicados.
- Identificar categorías de mantenimiento.
- Revisar fechas y duración de los eventos.
- Documentar criterios de inclusión y exclusión.
- Conservar los archivos originales sin modificaciones.

### Etapa 2. Análisis por equipo
Calcular indicadores como:
- Número de eventos.
- Downtime total.
- Downtime promedio y mediano.
- Duración máxima de paro.
- Frecuencia de paros prolongados.
- Tiempo entre eventos registrados.
- Distribución de tipos de falla.

### Etapa 3. Identificación de patrones
- Explorar relaciones entre frecuencia y duración.
- Analizar recurrencia.
- Probar clustering, inicialmente K-Means.
- Interpretar los grupos obtenidos.

### Etapa 4. Análisis predictivo
Evaluar posibles modelos supervisados, una vez definida una variable objetivo y el momento en que se realizaría la predicción.

## 6. Limitaciones actuales

- No contamos todavía con las horas reales de operación por equipo.
- No se ha recibido el diccionario oficial de variables.
- Existen categorías incompletas o inconsistentes.
- Los valores Downtime = 0 pueden representar eventos breves o errores de captura.
- No se debe interpretar automáticamente una mayor cantidad de tickets como menor confiabilidad del equipo.
- El clustering no predice por sí mismo cuándo ocurrirá una falla.

## 7. Información pendiente de FLEX

- Diccionario de columnas.
- Catálogos oficiales de categorías.
- Horas de operación por equipo.
- Posibles datos de producción por máquina.

## 8. Próximo avance

Construir un dataset analítico por equipo, acompañado de estadísticas descriptivas, visualizaciones e interpretaciones.

Posteriormente se evaluará la aplicación de clustering y modelos predictivos.

## 9. Confidencialidad

Los archivos originales, registros de tickets y resultados que revelen información interna de FLEX deben permanecer en almacenamiento autorizado.

No se publicarán datasets, descripciones confidenciales ni salidas sensibles en GitHub.
