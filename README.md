# MCDI517 · Pautas de solución

Pautas de las evaluaciones formativas y sumativas del curso **MCDI517** del Magíster en Ciencia de Datos e Inteligencia Artificial. Cada evaluación se resuelve con dos casos:

| Caso | Tipo de problema | Datos |
|---|---|---|
| [Diabetes](Diabetes/) | Clasificación: reingreso hospitalario antes de 30 días | Diabetes 130-US Hospitals for Years 1999–2008 (UCI Machine Learning Repository) |
| [ESI](ESI/) | Regresión: ingreso del trabajo principal de personas ocupadas | Encuesta Suplementaria de Ingresos 2022–2025 (INE) y pobreza comunal 2022 (Ministerio de Desarrollo Social y Familia) |

## Evaluaciones disponibles

| Evaluación | Diabetes | ESI |
|---|---|---|
| Formativa 1 · Mapa conceptual | [F1](Diabetes/Formativas/F1/) | [F1](ESI/Formativas/F1/) |
| Sumativa 1 · Planteamiento estratégico y preparación de datos | [S1](Diabetes/Sumativas/S1/) | [S1](ESI/Sumativas/S1/) |

## Qué contiene cada carpeta

- **Formativas:** mapa conceptual en PowerPoint editable (`.pptx`).
- **Sumativas:** informe en Word (`.docx`) y notebook de Jupyter (`.ipynb`) que genera todas las cifras y figuras del informe.

Los archivos dicen «Grupo X» porque son pautas, no entregas de un grupo.

## Cómo ejecutar los notebooks

1. Instalar Python 3.11 o superior y las librerías:
   `pip install pandas numpy scipy scikit-learn matplotlib openpyxl jupyter`
2. Abrir el notebook y ejecutar **Run All**.

Los datos **no están en el repositorio**: cada notebook los descarga desde su fuente oficial la primera vez que se ejecuta.

## Fuentes de datos

- Strack, B. et al. (2014). *Diabetes 130-US Hospitals for Years 1999–2008* [Conjunto de datos]. UCI Machine Learning Repository.
- Instituto Nacional de Estadísticas. *Encuesta Suplementaria de Ingresos 2022–2025* [Conjuntos de datos].
- Ministerio de Desarrollo Social y Familia. *Estimaciones de tasa de pobreza por ingresos por comuna 2022 (SAE)* [Conjunto de datos].
