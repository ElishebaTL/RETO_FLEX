# FLEX — Análisis de mantenimiento industrial

Proyecto académico de análisis de datos y aprendizaje automático aplicado a registros históricos de mantenimiento industrial.

## Equipo 6

- Elisheba Hannai Trejo Leyva
- Héctor Kenneth Ramos Velázquez
- Mateo Arminio

## Objetivo

Analizar los registros históricos de mantenimiento para identificar patrones de fallas, caracterizar los tiempos de paro (downtime) y explorar herramientas de apoyo a la priorización de equipos y a la planificación del mantenimiento.

El proyecto aborda tres tareas:

1. Clasificación de texto mediante el mapeo de Q → AB.
2. Estimación de la duración del downtime.
3. Estimación del tiempo hasta la próxima falla.

## Estado actual

**Fase:** Cierre experimental, integración de documentación y preparación de la entrega final.

Se desarrollaron análisis exploratorios, experimentos de clasificación y estimación, y análisis de indicadores de mantenimiento por equipo. Los resultados se interpretan como evidencia experimental de un proyecto académico, no como un sistema validado para operación industrial.

## Metodología

El flujo de trabajo sigue las etapas generales de CRISP-DM:

1. **Comprensión del negocio:** identificación de necesidades y aclaración del alcance con FLEX.
2. **Comprensión de los datos:** análisis exploratorio de registros, frecuencia de fallas, duración de paros y recurrencia por equipo.
3. **Preparación:** limpieza, transformación de variables y construcción de indicadores según la tarea.
4. **Modelado:** clasificación Q → AB, estimación del downtime y estimación del tiempo hasta la siguiente falla.
5. **Evaluación:** comparación de resultados mediante métricas adecuadas para cada tarea y análisis de sus limitaciones.
6. **Entrega:** documentación de los experimentos y recomendaciones para trabajo futuro. No implica despliegue en producción.

## Notebooks y resultados

| Análisis | Notebook o ubicación | Resultado de referencia |
| --- | --- | --- |
| Mapeo Q → AB | `notebooks/01_mapeo_Q_AB.ipynb` | Accuracy: 56.98%; F1 macro: 37.75%. |
| Predicción de downtime | `notebooks/02_prediccion_downtime.ipynb` | MAE de la mediana por equipo: 49.52 minutos; mediana global: 48.98 minutos. |
| EDA de downtime | `notebooks/FLEX_Downtime_RETO.ipynb` | Análisis exploratorio de registros e indicadores de mantenimiento. |
| Próxima falla | `notebooks/` — consultar el notebook correspondiente | MAE reportado: 6.07 días. |

Las métricas corresponden a los resultados de trabajo reportados por el equipo. Consultar los notebooks y el informe final para conocer las particiones, configuraciones y condiciones de evaluación. Verificar los nombres de los archivos y las cifras contra la versión definitiva antes de publicar este README.

### Interpretación

- **Accuracy:** proporción de clasificaciones correctas.
- **F1 macro:** promedio del F1 de las categorías con el mismo peso para cada una; complementa la accuracy cuando existe desbalance.
- **MAE:** error absoluto medio, expresado en minutos para downtime y días para próxima falla.

En downtime, la mediana global presenta un MAE ligeramente menor que la mediana por equipo. Por tanto, la estimación por equipo no demuestra una mejora sobre esa referencia según el MAE reportado. Las métricas de las tres tareas no son directamente comparables entre sí.

## Estructura del proyecto

```text
.
├── data/
│   ├── raw/          # Datos originales autorizados (locales)
│   └── processed/    # Datos transformados (locales)
├── notebooks/       # Análisis y experimentos
├── src/             # Funciones reutilizables
├── docs/            # Alcance y documentación metodológica
├── reports/         # Reportes de trabajo locales
├── requirements.txt
└── README.md
```

La estructura corresponde a la organización documentada del proyecto. Las carpetas locales excluidas de Git pueden requerir creación manual.

## Configuración y reproducción

1. Clonar el repositorio privado mediante su URL autorizada y abrir la carpeta raíz.
2. Crear un entorno virtual de Python:

   ```powershell
   python -m venv .venv
   ```

3. Activarlo en Windows PowerShell:

   ```powershell
   .\.venv\Scripts\Activate.ps1
   ```

4. Instalar las dependencias:

   ```powershell
   python -m pip install -r requirements.txt
   ```

5. Obtener los datos exclusivamente mediante los canales autorizados por FLEX y colocarlos en `data/raw/`, respetando las rutas requeridas por los notebooks.
6. Abrir los notebooks con un entorno compatible con Jupyter y seleccionar el intérprete de `.venv`.
7. Revisar las rutas de entrada, ejecutar las celdas en orden y consultar las métricas generadas. Realizar primero la preparación de datos que requiera cada notebook; no asumir dependencias entre notebooks sin revisar sus entradas y salidas.

Los datos no se distribuyen con el repositorio. Sin acceso autorizado a los archivos originales no es posible reproducir íntegramente los experimentos.

## Limitaciones y trabajo futuro

- Los resultados dependen de la calidad, cobertura y representatividad de los registros históricos.
- La clasificación de texto puede verse afectada por categorías poco frecuentes y descripciones ambiguas.
- Las estimaciones de duración y recurrencia deben interpretarse como aproximaciones, no como garantías de cuándo ocurrirá una falla.
- Se recomienda evaluar los modelos con registros posteriores y revisar su utilidad con especialistas de mantenimiento antes de considerar su uso operativo.

## Documentación

- `docs/alcance_proyecto.md`: alcance original del proyecto.
- `notebooks/`: metodología implementada, experimentos y evaluación.
- [Informe técnico final (PDF)](Reporte_Final_FLEX_IEEE.pdf)
- [Presentación final (PDF)](Mantenimiento%20predictivo%20en%20Flex%20Guadalajara.pdf)

## Confidencialidad

Este repositorio es privado y de uso académico.

Los archivos originales, datos procesados y resultados sensibles de FLEX no deben subirse al repositorio. No incluir descripciones reales de tickets, información interna ni salidas sensibles de notebooks en los commits. Revisar también las salidas incrustadas en los notebooks antes de compartirlos o integrarlos.

## Colaboración

Cada integrante trabaja en una rama propia. Los cambios se integran a `main` mediante Pull Requests después de una revisión por otro integrante.

No modificar directamente los archivos de `data/raw/`. Antes de la entrega, revisar que el repositorio contenga únicamente código, documentación y evidencias autorizadas, y que las instrucciones coincidan con la versión final.


## Reto académico complementario

Como parte de las actividades académicas, el equipo desarrolló un reto independiente del proyecto FLEX, centrado en la segmentación de miotubos en imágenes de microscopía mediante aprendizaje profundo.

- [Repositorio del reto de segmentación de miotubos](https://github.com/HectorKRVA01642284/RETO-MIOTUBOS_IMAGENES_2026)
