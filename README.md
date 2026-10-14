
# FLEX — Análisis de mantenimiento industrial

Proyecto académico de análisis de datos y aprendizaje automático.

## Equipo 6

- Elisheba Hannai Trejo Leyva
- Héctor Kenneth Ramos Velázquez
- Mateo Arminio

## Objetivo

Analizar registros históricos de mantenimiento y tiempos de paro de equipos industriales para identificar patrones de fallas y explorar qué equipos podrían requerir mayor atención.

## Estado actual

**Fase:** Preparación de datos y planificación del primer avance.

Actividades realizadas:
- Análisis exploratorio inicial (EDA).
- Sesión de preguntas y aclaraciones con FLEX.
- Prototipo de clasificación de texto Q → AB.
- Definición preliminar del enfoque de análisis por equipo.

## Estructura del proyecto

- `data/raw/`: archivos originales, exclusivamente locales.
- `data/processed/`: datos transformados, exclusivamente locales.
- `notebooks/`: análisis y experimentos.
- `src/`: funciones reutilizables de Python.
- `docs/`: alcance y documentación metodológica.
- `reports/`: reportes de trabajo locales.

## Configuración del entorno

1. Clonar el repositorio.
2. Crear un entorno virtual de Python.
3. Instalar las dependencias:

   pip install -r requirements.txt

4. Obtener los archivos de datos únicamente mediante
   los canales autorizados por FLEX.
5. Colocar los archivos en `data/raw/`.

## Metodología propuesta

1. Preparación y limpieza de datos.
2. Construcción de indicadores por equipo.
3. Análisis de frecuencia, duración y recurrencia.
4. Exploración de clustering.
5. Evaluación de posibles modelos predictivos.

## Documentación

Consultar `docs/alcance_proyecto.md` antes de comenzar.

## Confidencialidad

Este repositorio es privado y de uso académico.

Los archivos originales, datos procesados y resultados
sensibles de FLEX no deben subirse al repositorio.

No incluir descripciones reales de tickets, información
interna o salidas sensibles de notebooks en los commits.

## Colaboración

Cada integrante trabajará en una rama propia.

Los cambios se integrarán a `main` mediante Pull Requests
después de una revisión por otro integrante.

No modificar directamente los archivos de `data/raw/`.
