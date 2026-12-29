# Exclusión explícita e implícita de adultos mayores en ensayos clínicos: un abordaje mediante técnicas de minería de datos

Trabajo Final Integrador de la Especialización en Explotación de Datos y Descubrimiento del Conocimiento (FCEN-UBA).
Autor: Hugo Granchetti.

El trabajo caracteriza cómo los criterios de elegibilidad de los ensayos de fase III registrados en ClinicalTrials.gov
excluyen a las personas de 65 años o más:

- **Exclusión explícita:** un tope de edad menor de 65 años.
- **Exclusión implícita:** criterios que, sin mencionar la edad, afectan de manera desproporcionada a los adultos mayores
  (función renal, hepática o cardíaca, estado funcional, deterioro cognitivo, expectativa de vida, polifarmacia,
  institucionalización). Se extraen del texto libre con un sistema de reglas validado en 100 ensayos.

## Contenido del repositorio

```
├── Granchetti - Notebook TFI.ipynb   Notebook con todos los análisis, en el orden de Materiales y Métodos
├── requirements.txt                  Versiones de los paquetes con las que se corrió el TFI
├── docs/
│   └── Guía de anotación - Validación de las reglas en 100 ensayos.pdf            Guía de anotación de los dominios de exclusión implícita
├── salidas/                          Tablas, planillas de anotación y versiones generadas por el notebook
│   └── figuras/                      Figuras del TFI
└── data/                             No se incluye: ahí va la descarga de ClinicalTrials.gov (ver abajo)
```

## Cómo reproducir los análisis

1. Descargar de [ClinicalTrials.gov](https://clinicaltrials.gov) los estudios con tipo **Interventional** y fase
   **Phase 3**, sin filtro de fecha, en formato JSON. Guardar el archivo como `data/ctg-studies.json`.
   La descarga usada en el TFI es del 8 de noviembre de 2026 (50185 estudios). Una descarga posterior puede dar
   números algo distintos, porque el registro se actualiza en forma continua.
2. Crear un entorno con Python 3.11 e instalar las dependencias:

   ```
   pip install -r requirements.txt
   ```

3. Abrir el notebook desde la carpeta del repositorio y correrlo completo. La primera corrida lee el JSON (varios
   minutos) y lo guarda como `salidas/ensayos.parquet`; las siguientes leen el parquet.

El bosque aleatorio y SHAP (sección 8) tardan entre 20 y 40 minutos por modelo. Con `ENTRENAR_RF = False`, la opción
por defecto, se saltean si sus resultados ya están en `salidas/`.

## Pasos manuales

La validación de las reglas requiere pasos que no hace el código. Sus resultados están en `salidas/`:

- `desarrollo_reglas.xlsx`: revisión de la muestra de desarrollo (30 ensayos).
- `validacion_reglas.xlsx`: anotación manual de los 100 ensayos de validación.
- `validacion_reglas_claude.xlsx`: segunda anotación, hecha con un modelo de lenguaje (Claude, Anthropic) siguiendo la
  misma guía.
- `desacuerdos_anotacion.xlsx`: resolución de los desacuerdos entre ambas anotaciones (columna `decision_final`).
- `revision_limites_edad_texto_v2.xlsx` y `revision_edad_por_definicion.xlsx`: revisiones manuales de los análisis de
  sensibilidad.

## Datos

Los datos provienen de ClinicalTrials.gov, un registro público de la National Library of Medicine de EE. UU.
